Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * `Feed`
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash` (if the user is logged in, `Feed`)
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/:username`
  * `UserFeed`
* `/:username/post/:postId`
  * `Post`