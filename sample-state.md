# Sample State

```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: 'post title',
        body: 'post body'
      },
      2: {
        id: 2,
        title: null,
        body: "https;//github.com"
      }
    },
    followers: {
      2: {
        follower: 2,
        followee: 1
      },
      3: {
        follower: 3,
        followee: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {

  },
  session: {
    currentUserId: 1
  }
}