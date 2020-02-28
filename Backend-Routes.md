## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### **`users`**
* `GET api/users` - Returns the user information of displayed followed profile's posts
* `GET api/users/:userId/posts/` - Returns all posts from the current profile being viewed
* `POST api/users` - Sign up

### **`session`**
* `POST api/session` - Login
* `DELETE api/session` - Logout

### **`posts`**
* `GET api/posts/` - returns all posts from the profiles the current user is following
* `POST api/posts/` - creates a new post
* `PATCH api/posts/:id` - edits a post
* `DELETE api/posts/:id` - deletes a post

### **`follows`**
* `GET api/follows/` - returns all the follows of a certain user
* `POST api/follows/` - creates a new follow
* `DELETE api/follows/:id` - deletes a follow (unfollow)

### **`likes`**
* `GET api/likes/` - returns all likes for a post
* `POST api/likes/` - creates a new like
* `DELETE api/likes/:id` - deletes a like