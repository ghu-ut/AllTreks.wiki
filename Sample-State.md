```javascript
{
    entities: {
        users: {
            19: {
                id: 19,
                firstname: "Greta",
                lastname: "Hayes",
                email: "greta@hayes.com",
            },
            23: {
                id: 23,
                firstname: "Anna",
                lastname: "Johnson",
                email: "anna@johnson.com"
            }, 
            33: {
                id: 23,
                firstname: "Cheryl",
                lastname: "Strayed",
                email: "wild@wild.com"
            }
        },
        parks: {
            2: {
                id: 2,
                name: "North Cascades National Park",
                description: "Just three hours from Seattle, North Cascades National Park's rugged beauty is characterized by jagged peaks, deep forested valleys, cascading waterfalls, and over 300 glaciers — more than any other U.S. park outside of Alaska.",
                contact: "206-555-5555",
                parkType: "national"
            },
            5: {
                id: 5,
                name: "Acadia National Park",
                description: "Acadia National Park protects the natural beauty of the highest rocky headlands along the Atlantic coastline of the United States, an abundance of habitats, and a rich cultural heritage.",
                contact: "207-555-5555",
                parkType: "national"
            }
        },
        hikes: {
            1: {
                id: 1,
                name: "Blue Lake Trail",
                description: "The Blue Lake Trail is a 4.6 mile heavily trafficked out and back trail located near Chelan, Washington that features a lake and is rated as moderate. The trail offers a number of activity options and is best used from July until November. Dogs are also able to use this trail but must be kept on leash. Loop Trail is a 1.4 mile heavily trafficked loop trail located near Bar Harbor, Maine that features a lake and is rated as difficult. The trail is primarily used for hiking and is best used from May until October.",
                difficulty: "moderate",
                distance: 4.6,
                routeType: "out and back",
                parkId: 2
            },
            3: {
                id: 3,
                name: "Cascade Pass and Sahale Arm Trail",
                description: "Cascade Pass and Sahale Arm Trail is a 11.6 mile heavily trafficked out and back trail located near Rockport, Washington that features a lake and is rated as difficult. The trail is primarily used for hiking and is best used from June until October.The Blue Lake Trail is a 4.6 mile heavily trafficked out and back trail located near Chelan, Washington that features a lake and is rated as moderate. The trail offers a number of activity options and is best used from July until November. Dogs are also able to use this trail but must be kept on leash. Loop Trail is a 1.4 mile heavily trafficked loop trail located near Bar Harbor, Maine that features a lake and is rated as difficult. The trail is primarily used for hiking and is best used from May until October.",
                difficulty: "hard",
                distance: 11.6,
                routeType: "out and back",
                parkId: 2
            },
            4: {
                id: 4,
                name: "The Beehive Trail Loop",
                description: "The Beehive Loop Trail is a 1.4 mile heavily trafficked loop trail located near Bar Harbor, Maine that features a lake and is rated as difficult. The trail is primarily used for hiking and is best used from May until October.",
                difficulty: "hard",
                distance: 1.4,
                routeType: "loop",
                parkId: 5
            }
        },
        reviews: {
            8: {
                id: 8,
                rating: 5,
                activityDate: "2020-07-16",
                reviewText: "Loved this hike! Difficult but great views",
                userId: 19,
                hikeId: 4,
            },
            17: {
                id: 17 ,
                rating: 3,
                activityDate: "2020-10-01",
                reviewText: "Wouldn't recommend doing this hike while it's raining!",
                userId: 23,
                hikeId: 1,
            }
        }, 
        photos: {
            7: {
                id: 7,
                photoDate: "2020-07-16",
                caption: "view from The Beehive Trail Loop!",
                userId: 19,
                hikeId: 4
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        session: ["Incorrect username or password"],
        reviewForm: ["Exceeded review character limit"]
    },
    session: { currentUserId: 19 }
}

```