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
  attr_accessor :title, :author, :name # 追記
end
```
4. 必要に応じてバリデーション処理を書く。  
```
class ComicGenreForm
  include ActiveModel::Model
  attr_accessor :title, :author, :name

  # 以下、追記
  with_options presence: true do
    validates :title
    validates :author
    validates :name
  end
end
```
5. 保存処理のメソッドを記述する
```
class ComicGenreForm
  include ActiveModel::Model

  # 中略

  def save
    comic = Comic.create(title: title, author: author)
    genre = Genre.where(name: name).first_or_initialize
    genre.save

    # comicとgenreに中間テーブルがある場合はさらに以下のように追記していく
    # ComicGenre.create(comic_id: comic.id, genre_id: genre.id)
  end
end
```
6. コントローラーでFormオブジェクトのインスタンスを以下のように生成できるようになる。  
```
  def new
    @comic_genre = ComicGenreForm.new
  end
```  
※クラスを定義した時点でインスタンスの生成はできる。  
7. viewの`form_with`にインスタンスを渡して複数テーブルの入力フォームなどを実装する。  
```
<%= form_with model: @comic_genre, local: true do |f| %>
  <div>
    <%= f.label :title %>
    <%= f.text_field :title %>
  </div>
  <div>
    <%= f.label :author %>
    <%= f.text_field :author %>
  </div>
  <div>
    <%= f.label :name %>
    <%= f.text_field :name %>
  </div>
  <div>
    <%= f.submit '登録' %>
  </div>
<% end %>
```
8. コントローラーの処理を記述する。  
```
class ComicsController < ApplicationController
  def new
    @comim_genre = ComicGenreForm.new
  end

  def create
    @comic_genre = ComicGenreForm.new
    if @comic_genre.valid?
      @comic_genre.save
      redirect_to root_path
    else
      render :new
    end
  end
end
```

## Formオブジェクトによる複数モデル（複数テーブル）による一括編集
やったことないので、今度検証してみる。  
普通にモデル間のアソシエーションを利用して、編集したいレコードを引っ張ってくればできるので、そのやり方で十分ではあると思う。  
ただし、編集の時にFormオブジェクトではなく、アソシエーションを用いたやり方で編集する場合の唯一のデメリットとして、共通の部分テンプレートが使えないことがある。  
それ以外は特に目立ったデメリットはないので、工夫次第だとは思う→条件分岐でformを分けるなど（インスタンス変数名で分岐させるとか）

## その他
- Formオブジェクトの実装を学ぶために作った自分のリポジトリ  
<a href="https://github.com/samanosuke-akechi/tagtweet" target="_blank" rel="noopener noreferrer">tagtweet</a>  
- 本リポジトリでの確認するために作ったプルリク  
<a href="https://github.com/samanosuke-akechi/app-for-try-rails/pull/5" target="_blank" rel="noopener noreferrer">複数モデル・複数レコードの一括保存・編集フォームの実装方法確認 #5</a>  
また、form_withのmodelオプションの引数にformオブジェクトのインスタンスを引数として私た場合にurlの生成がうまくいかない可能性がある。その場合、formオブジェクトと同名のコントローラーを生成してルーティングを設定するなどで解消できるかは確認が必要。これが上記で書いた部分テンプレートが使えないもう一つの理由の詳細になる。

## 参考記事
特になし  