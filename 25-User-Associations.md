## SOLUTION:

Add a `user_id` foreign key column to `posts`.

```shell
$ bin/rails rails g migration add_user_id_to_posts
```

_add_user_id_to_posts.rb_
```ruby
class AddUserIdToPosts < ActiveRecord::Migration
  def change
    add_reference :posts, :user, index: true
  end
end
```

Migrate the database.

```shell
$ bin/rails rake db:migrate
```

Add a `belongs_to` association on the `Post` model, and include `user` in the default scope.

_app/models/post.rb_
```ruby
  belongs_to :user
  default_scope { order('updated_at DESC').includes(:category).includes(:user) }
```

Add a `has_many` association on the `User` model.

_app/models/user.rb_
```ruby
  has_many :posts
```

When posts are created, associate them with `current_user`.

_app/controllers/posts_controller.rb_
```ruby
  def create
    post = Post.new post_params
    post.user_id = current_user.id
```

Display the username on each post.

_app/views/posts/_slug.html.erb_
```erb
<div class="title"><a href="<%= post_url(post) %>"><%= post.title %></a></div>
<div class="tagline" title="<%= post.created_at %>">
  submitted <%= time_ago_in_words post.created_at %> ago
  to <%= link_to post.category.name, category_path(post.category) %>
  <%= "by #{post.user.username}" if post.user.present? %>
</div>
```

Got all that? Let's commit.

```shell
$ git add .
$ git commit -m "Associate users with posts."
```

### [[Next: Creating Comments|26 Creating Comments]]
