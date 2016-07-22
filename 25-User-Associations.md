## SOLUTION:

Add a `user_id` foreign key column to `posts`.

```shell
$ bin/rails g migration AddUserRefToPosts user:references
```

_add_user_ref_to_posts.rb_
```ruby
class AddUserRefToPosts < ActiveRecord::Migration
  def change
    add_reference :posts, :user, index: true, foreign_key: true
  end
end
```

The generator automatically adds a foreign key constraint as well, enforcing referential integrity at the database level.

Migrate the database.

```shell
$ bin/rake db:migrate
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
