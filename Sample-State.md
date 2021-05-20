    {
    entities: {
        stories: {
            1: {
                id: 1,
                body: "Musings on sweet potatoes",
                userId: 11,
            },
            2: {
                id: 2,
                body: "Basil? The new cilantro?",
                userId: 25,
            },
            3: {
                id: 3,
                body: "Have hydroponic, will travel",
                userId: 11,
            }
        },
        users: {
            11: {
                id: 11,
                username: "xXCool_FarmerXx",       
            },
        },
    },
        ui: {
            loading: true/false,
            modal: true/false
    },
        errors: {
            login: ["Incorrect username/password combination"],
            storyForm: ["Story body cannot be blank"],
        },
        session: { currentUserId: 25 }
    }