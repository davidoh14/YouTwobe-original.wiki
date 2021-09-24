```
{ 
    entities: {
        users: {
            1: {
               id: 1,
               username: "username1",
               email: "email1@email.com"
               subscribers: 75940
            },
            2: {
               id: 2,
               username: "username2",
               email: "email2@email.com",
               subscribers: 42
            },
            3: {
               id: 3,
               username: "username3",
               email: "email3@email.com",
               subscribers: 3621
            },
            
        },
        videos: {
            51: {
                id: 51,
                title: "Potion Seller",
                description: "A knight visits a potion seller before war",
                uploaderId: 3 
                likes: 70412,
                comments: 400
             },
            22: {
                id: 22,
                title: "Man jumps into frozen pool",
                description: "My new band is named Syskill",
                uploaderId: 1 
                likes: 148501,
                comments: 6129
             },
            8: {
                id: 8,
                title: "clickbait",
                description: "You won't believe",
                uploaderId: 2 
                likes: 1269050,
                comments: 98129
             },
        },
        comments: {
             320: {
                 id: 320,
                 authorId: 1,
                 videoId: 8
             },
             17: {
                 id: 17,
                 authorId: 2,
                 videoId: 51
             },
        },
        likes: {
           37: {
              id: 37,
              likerId: 1,
              videoId: 8
           }, 
           81: {
              id: 81,
              likerId: 2,
              videoId: 22
           },
        },
        subscriptions: {
            1: {
              id: 1,
              subscriberId: 1,
              subscribeeId: 3
            },
            2: {
              id: 2,
              subscriberId: 3,
              subscribeeId: 2
            },
        }
    }

    ui: {
       loading: true/false,
       modal: true/false
    },

    session: { currentUserId: 2 },

    errors: {
       login: ["Invalid login credentials"],
       sign_up: ["Invalid login credentials"],
       video: ["Title cannot be blank"],
       comment: ["Comment cannot be blank"],
    }
}


```