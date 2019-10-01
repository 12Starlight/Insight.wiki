```javascript
{
  entities: {
    posts: {
      1: {
        id: 13,
        body: "bears love honey pots",
        authorId: 12,
      },
      2: {
        id: 12,
        body: "bees make the honey bears love so much",
        authorId: 12,
      },
      3: {
        id: 3,
        body: "bees do not like bears",
        authorId: 25,
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        authoredChirpIds: [1, 3],        
      },
      25: {
        id: 25,
        username: "banana bear",
        authoredPostIds: [3],
        imgUrl: "https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/0bbb6469-33d8-4d7d-ab72-04276a908a6f/dj7vob-5f6ac22e-225c-4b87-873d-3cc412f0cbe2.png?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7InBhdGgiOiJcL2ZcLzBiYmI2NDY5LTMzZDgtNGQ3ZC1hYjcyLTA0Mjc2YTkwOGE2ZlwvZGo3dm9iLTVmNmFjMjJlLTIyNWMtNGI4Ny04NzNkLTNjYzQxMmYwY2JlMi5wbmcifV1dLCJhdWQiOlsidXJuOnNlcnZpY2U6ZmlsZS5kb3dubG9hZCJdfQ.EIYR3sjZmD7IKzahjQ7OMxndbBSvOXAN1ncpGJ9rclI"
      }
    },
    PostLikes: {
      10: {
        likerId: 11,
        postId: 1,
      },
      11: {
        likerId: 25,
        postId: 1,
      },
      12: {
        likerId: 25,
        postId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Post body cannot be blank"],
  },
  session: { currentUserId: 25 }
}