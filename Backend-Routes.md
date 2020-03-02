## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### **`users`**
* `GET api/users` - Returns the user information of displayed followed profile's posts
* `POST api/users` - Sign up

### **`session`**
* `POST api/session` - Login
* `DELETE api/session` - Logout

### **`posts`**
* `GET api/posts/:id` - returns a post
* `POST api/posts/` - creates a new post
* `PATCH api/posts/:id` - edits a post
* `DELETE api/posts/:id` - deletes a post

### **`follows`**
* `POST api/follows/` - creates a new follow
* `DELETE api/follows/:id` - deletes a follow (unfollow)

### **`likes`**
* `POST api/likes/` - creates a new like
* `DELETE api/likes/:id` - deletes a like