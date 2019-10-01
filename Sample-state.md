``` js
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "ujpyon@gmail.com",
                fname: "Jae",
                lname: "Pyon",
                projectIds: [1, 2, 3, 4],
                appreciatedProjectIds: [],
            },
            2: {
                id: 2,
                email: "soloak@gmail.com",
                fname: "Sol",
                lname: "Oak",
                projectIds: [6, 8],
                appreciatedProjectIds: [1],
            },
            3: {
                id: 3,
                email: "schoi@gmail.com",
                fname: "Shawn",
                lname: "Choi",
                projectIds: [5],
                appreciatedProjectIds: [2],
            },
            4: {
                id: 4,
                email: "luthoryi@gmail.com",
                fname: "Luthor",
                lname: "Yi",
                projectIds: [],
                appreciatedProjectIds`: [],
            },
        },
        projects: {
            1: {
                id: 1,
                artistId: 1,
                title: "Illustrations: People of ODA",
                description: "This is an illustrations project I started through sketching classmates. Thought I would share it with y'all!",
                imageUrls: ["img_url_1...", "img_url_2...", "img_url3..."],
                commentIds: [1,2,3,4,5],
                appreciations: 18,
            },
            2: {
                id: 2,
                artistId: 1,
                title: "Architecture: Breaking Conventions",
                description: "A study in architectural design of buildings that break the conventions of traditional styles.",
                imageUrls: ["img_url_1...", "img_url_2...", "img_url3..."],
                commentIds: [],
                appreciations: 4,
            },
            3: {
                id: 3,
                artistId: 1,
                title: "2019 Summer Sketches",
                description: "Here's a portfolio of sketches done during this summer's illustration class, hope you enjoy!",
                imageUrls: ["img_url_1...", "img_url_2...", "img_url3..."],
                commentIds: [],
                appreciations: 11,
            },
            4: {
                id: 4,
                artistId: 1,
                title: "Advanced Design: Design for Westbrook Middle School",
                description: "This is my proposal for the design of Westbrook Middle School in Paramus, NJ. The design features a unique organization of spaces that allow students to have specified spaces to congregate as well as quiet time for classes to be held. Feedback is welcome.",
                imageUrls: ["img_url_1...", "img_url_2...", "img_url3..."],
                commentIds: [],
                appreciations: 6,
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
        },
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