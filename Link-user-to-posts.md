### Add user_id column to posts table, run:
```
bin/rails g migration AddUserIdToPosts user:references
```
### Migrate db (local), run:
```
rails db:migrate
```
### In app/models/user.rb, add:
```
has_many :posts, dependent: :destroy
```
### In app/models/post.rb, add:
```
validates :user_id, presence: true
belongs_to :user
```
### In app/controllers/posts_controller.rb
- Fix new & create method in order to make the post belong to user
```
def new
  @post = current_user.posts.new
end

def create
  @post = current_user.posts.create(post_params)
  redirect_to posts_url
end
```
- Only the sign in user can do the post
```
before_action :authenticate_user!
```

