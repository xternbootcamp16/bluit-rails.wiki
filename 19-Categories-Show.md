Now that we have relationships between posts and categories, seems like we ought to be able to browse posts by categories. Let's make `categories#show` do just that.

What will we need to do in the controller's `show` method? As usual for a `show` action, we'll grab the appropriate instance of `Category`.

_app/controllers/categories_controller.rb_
```ruby
  def show
    @category = Category.find params[:id]
  end
```

In our view, we'll want to iterate over each post in that category. If we call @category.posts, it will load the posts from the database _at that time_. Since we know we'll always need the posts in this view, we can load them in the controller in the very same query as the category itself using `includes`.

```ruby
  def show
    @category = Category.includes(:posts).find(params[:id])
  end
```

Moving on to the view, let's start simple. We'll display the title and description of our category.

New file: _app/views/categories/show.html.erb_
```erb
<div class="category">
  <h2><%= @category.title %></h2>
  <div class="description"><%= @category.description %></div>
</div>
```

Remember the `sidebar` attribute we added? How can we display the value of that attribute in the sidebar? The thing is, the sidebar is in the _layout_, not in the view. Just as we `yield` the output of our view in the layout, we can `yield` other data to the layout, using the [`content_for`](http://api.rubyonrails.org/classes/ActionView/Helpers/CaptureHelper.html#method-i-content_for) method from [`ActionView::Helpers::CaptureHelper`](http://api.rubyonrails.org/classes/ActionView/Helpers/CaptureHelper.html).

> Calling [#content_for](http://api.rubyonrails.org/classes/ActionView/Helpers/CaptureHelper.html#method-i-content_for) stores a block of markup in an identifier for later use. In order to access this stored content in other templates, helper modules or the layout, you would pass the identifier as an argument to `content_for`.

> Note: `yield` can still be used to retrieve the stored content, but calling `yield` doesn't work in helper modules, while `content_for` does.

Let's define a helper method to store data in a `:sidebar` identifer.

_app/helpers/application_helper.rb_
```ruby
  def sidebar(sidebar_content)
    content_for(:sidebar) { sidebar_content }
  end
```

We can then call that method from our view to store some data. We'll add it at the very beginning of the view.

_app/views/categories/show.html.erb_
```erb
<% sidebar(@category.sidebar) -%>
```

Now the `:sidebar` identifier will be storing the value of `@category.sidebar`. We can use `yield` in our layout to retrieve that data and display it under the links in our sidebar.

_app/layouts/application.html.erb_
```erb
        <nav id="sidebar">
          <%= link_to 'Submit a new link', new_post_path %>
          <%= link_to 'Submit a new text post', new_post_path(post_type: :text) %>
          <%= link_to 'Create a new category', new_category_path %>
          <div><%= yield :sidebar %></div>
        </nav>
```

Let's add a tiny bit of CSS:

_app/assets/stylesheets/style.scss_
```scss
.category {
  h2 {
    margin-top: 0;
  }
  .description {
    padding-bottom: 0.5em;
    border-bottom: 1px solid gray;
    margin-bottom: 0.5em;
  }
}
```

If you can see the title, description, and sidebar for categories, go ahead an make an incremental commit. I'm going to use the abbreviation "WIP" to indicate that this commit contains a work-in-progress.

```shell
$ git add .
$ git commit -m "WIP display category data on `categories/show`."
```

There's something very obviously missing from this page still: Posts. We really want them to display just as they do on _posts/index_. Are you thinking what I'm thinking? It's partial time.

## LAB

Extract post display from _posts/index_ into a partial, and render the partial in _categories/show_ to display only the posts in a particular category.

### [[Next: Posts in Categories Show|19b Categories Show]]
