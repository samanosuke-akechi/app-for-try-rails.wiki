## Formオブジェクトによる複数モデル（複数テーブル）の一括登録・更新
複数モデルの一括保存はFormオブジェクトを利用して実装する。  

### 実装手順
前提として、2つのモデルを既に生成している状態であることとする。  
例として、ComicモデルとGenreモデルがあるとする。  
また、以下の手順内で例として示すコードはあくまで一例なので、実際にエラーなくきっちり動くかは保証していない。（模倣する場合は逐次チェックが必要）  

1. modelsディレクトリ以下に新しくrubyファイルを生成する。この際のファイル名の決まりはないが、2つのモデルに関連があると分かるような名前にすると望ましい。  
例.`comic_genre_form.rb`  
2. 以下のようにクラスを定義する。  
```
class ComicGenreForm
  include ActiveModel::Model
end
```  
※`include ActiveModel::Model`を定義することで、そのクラスにform_withなどのヘルパーやバリデーションなどモデルとしての機能を持たせることができる。  

3. 保存したい複数のテーブルのカラム名全てを属性地として扱うために以下のように定義する。  
```
class ComicGenreForm
  include ActiveModel::Model
  attr_accessor :comic, :genres # 追記
end
```
4. 必要に応じてバリデーション処理を書く。  
```
class ComicGenreForm
  include ActiveModel::Model
  attr_accessor :comic, :genres

  # 以下、追記
  with_options presence: true do
    validates :comic
  end
end
```
5. オブジェクトの初期化時の処理を記述する。またdelegateでpersisted?メソッドを定義する  
```
class ComicGenreForm
  include ActiveModel::Model
  GENRE_NUM = 3 # 追記
  attr_accessor :comic, :genres

  # form_withでPOSTとPATCHを判断するのに必要
  delegate :persisted?, to: :comic # 追記

  中略

  def initialize(params = [], comic_id: nil)
    if params.present? && comic_id.nil?
      self.comic = Comic.new(params['comic'])
      self.genres = params['genres'].map { |genre| Genre.new(genre) }
    else
      self.comic = Comic.find_or_initialize_by(id: comic_id)
      self.genres = self.comic.persisted? ? self.comic.genres : GENRE_NUM.times.map { Genre.new }
    end
  end
```  
ComicGenreFormモデルのオブジェクト生成する際の処理を書いている。  
引数にはformから送信されたパラメーターを受け取れるようにするのと、更新時にそのレコードのidを入れられるようにしている。  
引数によって新規作成・登録、編集・更新に対応してオブジェクトを生成する。  
上記の場合はComicモデルとGenreモデルのオブジェクトを生成する。  
複数レコードを一括で登録するために定数に同時登録したいレコードの数字を定義して、複数のオブジェクトを生成している。  
persisted?は、そのモデルのオブジェクトが登録済みのものかを判定するメソッド。これを対応するmodelから継承することでform_withにてPOSTなのかPATCHなのかを判定させることができる。これは後で登録と更新のフォームを部分テンプレートに統一するために必要になる。  

6. 登録・更新処理のメソッドを定義する
```
class ComicGenreForm
  include ActiveModel::Model

  # 中略

  def save
    ActiveRecord::Base.transaction do
      result = comic.save

      genres.each do |genre|
        genre.comic = comic
        result &= genre.save
      end

      # 意図的にrollback返さないとバリデーションに引っかかったところ以外が保存される
      raise ActiveRecord::Rollback unless result
      result
    end
end

  def update(params)
    ActiveRecord::Base.transaction do
      result = comic.update(params['comic'])

      genres.each do |genre|
        result &= genre.update(params['genres'][genre.id.to_s])
      end

      raise ActiveRecord::Rollback unless result
      result
    end
  end
```  
登録・更新のためにsaveとupdateを定義。  
`ActiveRecord::Base.transaction`で処理をくくることでエラー発生時にrollbackされるようにしている。  
resultにComicとGenreモデルのsaveとupdateの返り値を代入する時に`&=`を使うとfalseが発生した時に上書きされる(以降にtrueがあってもfalseのまま)。  
各モデルにバリデーションを記述しておくことで、それをそのまま利用できる。  
また、意図的に`raise ActiveRecord::Rollback unless result`で意図的にrollbackを返しているのは、そうしないとどこかでバリデーションに引っかかったとしても、それ以外の部分で登録・更新処理は進んでしまうため、どこかでバリデーションに引っかかった際にすべてrollbackされるようにするため。  
`ActiveRecord::Rollback`の返り値はnil  

7. コントローラーでFormオブジェクトのインスタンスを以下のように生成できるようになる。  
```
  def new
    @comic_genre = ComicGenreForm.new
  end
```  
※クラスを定義した時点でインスタンスの生成はできる。  

8. viewの`form_with`にインスタンスを渡して複数テーブルの入力フォームなどを実装する。  
```
<%= form_with model: @comic_genre, url: @comic_genre.comic, local: true do |f| %>
  <%= fields_for 'comic_genre[comic]', f.object.comic do |ff| %>
    <div>
      <%= ff.label :title %>
      <%= ff.text_field :title %>
    </div>
    <div>
      <%= ff.label :author %>
      <%= ff.text_field :author %>
    </div>
  <% end %>
  <div>
    <% f.object.genres.each do |genre| %>
      <%= fields_for 'comic_genre[genres][]', genre do |ff| %>
        <%= ff.label :name %>
        <%= ff.text_field :name %>
      <% end %>
    <% end %>
  </div>
  <div>
    <%= f.submit '登録' %>
  </div>
<% end %>
```
上記は部分テンプレートのもので、それをnew.html.erbとedit.html.erbで引き込んで利用する。  

9. コントローラーの処理を記述する。  
```
class ComicsController < ApplicationController
  def index
    @comics = Comic.all.includes(:genres).order(created_at: :desc)
  end

  def new
    @comic_genre = ComicGenreForm.new
  end

  def create
    @comic_genre = ComicGenreForm.new(comic_genre_params)
    if @comic_genre.save
      redirect_to action: :index
    else
      render :new
    end
  end

  def edit
    @comic_genre = ComicGenreForm.new(comic_id: params[:id])
  end

  def update
    @comic_genre = ComicGenreForm.new(comic_genre_params, comic_id: params[:id])
    if @comic_genre.update(comic_genre_params)
      redirect_to comics_path
    else
      render :edit
    end
  end

  private

  def comic_genre_params
    params.require(:comic_genre).permit(comic: [:title, :author], genres: :name)
  end
end
```  

## その他
- Formオブジェクトの実装を学ぶために作った自分のリポジトリ  
<a href="https://github.com/samanosuke-akechi/tagtweet" target="_blank" rel="noopener noreferrer">tagtweet</a>  
- 本リポジトリでの確認するために作ったプルリク  
<a href="https://github.com/samanosuke-akechi/app-for-try-rails/pull/5" target="_blank" rel="noopener noreferrer">複数モデル・複数レコードの一括保存・編集フォームの実装方法確認 #5</a>  
また、form_withのmodelオプションの引数にformオブジェクトのインスタンスを引数として私た場合にurlの生成がうまくいかない可能性がある。その場合、formオブジェクトと同名のコントローラーを生成してルーティングを設定するなどで解消できるかは確認が必要。これが上記で書いた部分テンプレートが使えないもう一つの理由の詳細になる。  
- 本リポジトリで実装した時のプルリクエスト  
[Formオブジェクトによる登録・更新処理 #6](https://github.com/samanosuke-akechi/app-for-try-rails/pull/6)  

## 参考記事
- [【Rails6】form_withとfields_forのmodel・インスタンス指定方法](https://ryucoding.com/programming/rails6-form_withfields_for)  
form_withとfields_forの使い方の紹介をしている。またfields_forのparamsの形を紹介している部分があり、そこは特に参考になる。  
- [Railsで #update のできるFormObjectを作る](https://tech.actindi.net/2021/08/15/001308?utm_source=feed)  
Formオブジェクトでのupdateの実装をしたソースコードを載せている記事  
- [Railsドキュメント-persisted?](https://railsdoc.com/page/model_persisted_q)  
- [【Rails】DBに保存済みかどうかをチェックするpersisted?メソッドについて簡単に解説するよ](https://techtechmedia.com/persisted-rails/)  
Railsドキュメントには解説がないに等しいが、こちらの記事では簡単な解説が書かれている。  