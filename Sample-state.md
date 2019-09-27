``` js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Jae Pyon",
                email: "ujpyon@gmail.com",
                projectIds: [1, 2, 3, 4],
                imageIds: [],
                appreciationIds: [],
            },
            2: {
                id: 2,
                username: "Sol Oak",
                email: "soloak@gmail.com",
                projectIds: [6, 8],
                imageIds: [],
                appreciationIds: [1],
            },
            3: {
                id: 3,
                username: "Shawn Choi",
                email: "schoi@gmail.com",
                projectIds: [5],
                imageIds: [],
                appreciationIds: [2],
            },
            4: {
                id: 4,
                username: "Luthor Yi",
                email: "luthoryi@gmail.com",
                projectIds: [],
                imageIds: [],
                appreciationIds: [],
            },
        },
        projects: {
            1: {
                id: 1,
                artistId: 1,
                title: "Illustrations: People of ODA",
                description: "This is an illustrations project I started through sketching classmates. Thought I would share it with y'all!",
                imageIds: [1,2],
                commentIds: [1,2,3,4,5],
                views: 150,
                appreciations: [1,2],
            },
            2: {
                id: 2,
                artistId: 1,
                title: "Architecture: Breaking Conventions",
                description: "A study in architectural design of buildings that break the conventions of traditional styles.",
                imageIds: [3],
                commentIds: [],
                views: 388,
                appreciations: [],
            },
            3: {
                id: 3,
                artistId: 1,
                title: "2019 Summer Sketches",
                description: "Here's a portfolio of sketches done during this summer's illustration class, hope you enjoy!",
                imageIds: [4],
                commentIds: [],
                views: 129,
                appreciations: [],
            },
            4: {
                id: 4,
                artistId: 1,
                title: "Advanced Design: Design for Westbrook Middle School",
                description: "This is my proposal for the design of Westbrook Middle School in Paramus, NJ. The design features a unique organization of spaces that allow students to have specified spaces to congregate as well as quiet time for classes to be held. Feedback is welcome.",
                imageIds: [5],
                commentIds: [],
                views: 1534,
                appreciations: [],
            },

        },
        comments: {
            1: {
                id: 1,
                authorId: 2,
                projectId: 1,
                body: "Awesome illustrations! They came out amazing!",
            }
            2: {
                id: 2,
                authorId: 3,
                projectId: 1,
                body: "Keep up the great work.",
            }
            3: {
                id: 3,
                authorId: 4,
                projectId: 1,
                body: "What kind of tablet do you use to create these?",
            }
            4: {
                id: 4,
                authorId: 1,
                projectId: 1,
                body: "Thanks! I used a Huion tablet for all of them, using mostly Adobe Illustrator.",
            }
        }
        images: {
            1: {
                id: 1,
                url: "some-image-url/...",
            }
            2: {
                id: 2,
                url: "some-image-url/...",
            }
            3: {
                id: 3,
                url: "some-image-url/...",
            }
            4: {
                id: 4,
                url: "some-image-url/...",
            }
            5: {
                id: 5,
                url: "some-image-url/...",
            }
        }
        appreciations: {
            1: {
                id: 1,
                appreciatorId: 2,
                projectId: 1,
            },
            2: {
                id: 2,
                appreciatorId: 3,
                projectId: 1
            },

        }
        ui: {
            loading: true / false
        },
        errors: {
            login: ["Incorrect username/password combination", "Password is too short"],
            comments: ["You must be logged in to comment"],
            appreciations: ["You must be logged in to give an appreciation"],
    },
        session: { currentUserId: 1 }
    }
```