``` js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Jae Pyon",
        email: "ujpyon@gmail.com",
        authorId: ,
      },
      2: {
        id: 2,
        username: "Sol Oak",
        email: "soloak@gmail.com",
        authorId: ,
      },
      3: {
        id: 3,
        username: "Shawn Choi",
        email: "schoi@gmail.com",
        authorId: ,
      }
    },
    portfolios: {
      1: {
        id: 1,
        artistId: 1,
        views: [150],
      },

    },
    chirpLikes: {
      10: {
        likerId: 11,
        chirpId: 1,
      },
      11: {
        likerId: 25,
        chirpId: 1,
      },
      12: {
        likerId: 25,
        chirpId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination", "Password is too short"],
    comments: ["You must be logged in to comment"],
    likes: 
  },
  session: { currentUserId: 25 }
}
```