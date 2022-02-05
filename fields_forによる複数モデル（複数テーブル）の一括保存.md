複数モデルによる一括保存をfields_forで実装するパターン

### 実装手順
前提として、2つのモデルを既に生成していて、アソシエーションも記述済みであること。  
```
class Comic < ApplicationRecord
  has_many :genres
end
```
```
class Genre < ApplicationRecord
  belongs_to :comic
end
```

1.親モデル（comicモデル)に子モデルの保存のために以下のように記述する
```
accepts_nested_attributes_for :genres, allow_destroy: true
# accepts_nested_attributes_forはアソシエーションを組んだモデル同士をまとめて保存するためのRailsのメソッド。引数には関連名を書く(1:1なら単数形)
```
2.以下のように保存用のテンプレートを記述する
```
<%= form_with model: @comic, local: true do |f| %>
  <div>
    <%= f.label :title %>
    <%= f.text_field :title %>
  </div>
  <div>
    <%= f.label :author %>
    <%= f.text_field :author %>
  </div>
  <div>
    <%= f.fields_for :genres do |tag| %>
      <%= tag.label :name %>
      <%= tag.text_field :name %>
    <% end %>
  </div>
  <div>
    <%= f.submit '登録' %>
  </div>
<% end %>
```
3.コントローラーに保存処理を以下のように記述する
```
class ComicsController < ApplicationController
  def new
    @comic = Comic.new
    @genre = @comic.genres.new # 子モデルの空インスタンスも必ず生成すること
  end

  def create
    @comic = Comic.new(comic_params) #　ここでは子モデルの空インスタンスは必要ない
    if @comic.save
      redirect_to action: :index
    else
      render :new
    end
  end

  private

  def comic_params # 以下の`テーブル名_attributes`が必ず必要
    params.require(:comic).permit(:title, :author, genres_attributes: [:name, :_destroy, :id])
  end
end
# `テーブル名_attributes`の引数に子モデルのカラムを記述する。また、:_destroyと:idは必要ないがこれを書くことで更新と削除もいい感じやってくれるらしい
```

### その他
軽く確認するためにコードを書いてすぐに消しているので、特にコードは残してはいない。

### 参考記事
- [【Rails】１つの入力フォームで複数テーブルにデータを保存する方法【fields_for】](https://qiita.com/koki_73/items/bc4ca80ab43e84d9704f)  
- [fields_forの上手な使い方](https://qiita.com/kouuuki/items/5daf2b5f34273d8457f7)  
- [【Rails6】form_withとfields_forのmodel・インスタンス指定方法](https://ryucoding.com/programming/rails6-form_withfields_for)