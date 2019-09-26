``` js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "Jae Pyon",
                email: "ujpyon@gmail.com",
                portfolioIds: [1, 2, 3, 4],
                imageIds: [],
                appreciationIds: [],
            },
            2: {
                id: 2,
                username: "Sol Oak",
                email: "soloak@gmail.com",
                portfolioIds: [6, 8],
                imageIds: [],
                appreciationIds: [1],
            },
            3: {
                id: 3,
                username: "Shawn Choi",
                email: "schoi@gmail.com",
                portfolioIds: [5],
                imageIds: [],
                appreciationIds: [2],
            },
            4: {
                id: 4,
                username: "Luthor Yi",
                email: "luthoryi@gmail.com",
                portfolioIds: [],
                imageIds: [],
                appreciationIds: [],
            },
        },
        portfolios: {
            1: {
                id: 1,
                artistId: 1,
                title: "Illustrations: People of ODA",
                description: "Illustrations depicting the people of the company. Thought I would share it as a collection of portfolio drawings to share with you all!",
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
                description: "Here's a portfolio of sketches done during this summer, hope you enjoy!",
                imageIds: [4],
                commentIds: [],
                views: 129,
                appreciations: [],
            },
            4: {
                id: 4,
                artistId: 1,
                title: "OMA / INTERIOR DESIGN - THE FUTURE OF COMFORT",
                description: "OMA is proud to present the latest in interior design. Our designs focus on fostering dialogue between people in a public setting through organization of furniture.",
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
                portfolioId: 1,
                body: "Awesome illustrations! They came out amazing!",
            }
            2: {
                id: 2,
                authorId: 3,
                portfolioId: 1,
                body: "Keep up the great work.",
            }
            3: {
                id: 3,
                authorId: 4,
                portfolioId: 1,
                body: "What kind of tablet do you use to create these?",
            }
            4: {
                id: 4,
                authorId: 1,
                portfolioId: 1,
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
                portfolioId: 1,
            },
            2: {
                id: 2,
                appreciatorId: 3,
                portfolioId: 1
            },

        }
        ui: {
            loading: true / false
        },
        errors: {
            login: ["Incorrect username/password combination", "Password is too short"],
                comments: ["You must be logged in to comment"],
                    likes: ["You must be logged in to give an appreciation"],
    },
        session: { currentUserId: 1 }
    }
```