VentureCamp potential sample state 

```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'batman',
                email: 'dark_knight@justice_league.com',
            },
            2: {
                id: 2,
                username: 'Superman',
                email: 'superman@justice_league.com',            
            }
        },
        listings: {
            1: {
                id: 1,
                hostId: 1,
                name: 'The Batcave',
                description: 'Cave',
                city: 'New York',
                state: 'NY',
                country: 'United States',
                capacity: 10,
                hiking: true,
                biking: true,
                rockClimbing: true,
                fishing: false,
                horsebackRiding: false,
                wifi: true,
                pets: true,
                toilet: true,
                shower: false,
                campfire: false,
                price: '$350',
                checkin: 5/5/23,
                checkout: 5/10/23,
                longitude: 250,
                latitude: 300
            },
            2: {
                id: 2,
                hostId: 2,
                name: 'Supermans Fortress',
                description: 'Castle',
                city: 'Juneau',
                state: AK,
                country: 'United States',
                capacity: 20,
                hiking: true,
                biking: true,
                rockClimbing: true,
                fishing: false,
                horsebackRiding: false,
                wifi: true,
                pets: true,
                toilet: true,
                shower: false,
                campfire: false,
                price: '$350',
                checkin: 6/11/23,
                checkout: 6/20/23,
                longitude: 250,
                latitude: 300
            }
        },
        bookings: {
            1: {
                id: 1,
                listingId: 1,
                userId: 1,
                checkin: 5/5/23,
                checkout: 5/10/23,
                numberOfGuests: 1
            },
            2: {
                id: 2,
                listingId: 2,
                userId: 2,
                checkin: 6/11/23,
                checkout: 6/20/23,
                numberOfGuests: 1
            }
        },
        reviews: {
            1: {
                id: 1,
                authorId: 1,
                listingId: 1,
                title: 'Nights in the cave',
                body: "It gets cold so pack warm and bring flashlights",
            },
            2: {
                id: 2,
                authorId: 2,
                listingId: 2,
                title: "Living like Superman",
                body: "Best when you have friends but don't get too close to the kryptonite",
            }
        },
        session: {
            currentUserId: 1
        },
        errors: {
            login: ["Incorrect username/password combination"],
            listingForm: ["Listing description cannot be blank"]
        },
    }
}

```