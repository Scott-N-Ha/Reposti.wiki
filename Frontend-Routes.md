Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * `Feed`
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash` (if the user is logged in, `Feed`)
  * All posts from users that the current user is following
  * New post `PostForm`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/:username`
  * `UserFeed`
  * All posts from the user
* `/:username/post/:postId`
  * `Post`
  * All comments on the current post
  * New comment `CommentForm`