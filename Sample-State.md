## Sample State
```
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: 'Joshua',
                lastName: 'Kim',
                email: 'Josh@gmail.com'
            },
            2: {
                id: 2,
                firstName: 'Bob',
                lastName: 'Smith',
                email: 'Bob@gmail.com'
            },
            3: {
                id: 3,
                firstName: 'John',
                lastName: 'Richardson',
                email: 'John@gmail.com'
            }
        },
        listings: {
            1: {
                id: 1,
                hostId: 1,
                name: 'Cheap Vacation on the Beach',
                description: 'Very affordable room with a beautiful view of Miami Beach',
                address: '',
                city: 'Miami',
                state: 'Florida',
                numBedrooms: 4,
                numBathrooms: 2,
                price: 100
            },
            2: {
                id: 2,
                hostId: 2,
                name: 'Cozy and Clean Room in Brooklyn',
                description: 'A private peaceful room with your own bathroom',
                address: '',
                city: 'Brooklyn',
                state: 'New York',
                numBedrooms: 1,
                numBathrooms: 1,
                price: 60
            }
        },
        reservations: {
            1: {
                id: 1,
                reserverId: 1,
                listingId: 1,
                startDate: 01-01-2023,
                endDate: 01-07-2023
            }
        },
        reviews: {
            1: {
                id: 1,
                reviewerId: 1,
                listingId: 1,
                body: 'Enjoyed my stay.',
                rating: 4
            }
        },
        ui: {
            loading: true/false,
            modal: true/false
        },
        errors: {
            login: ["Incorrect email and/or password"],
            listingForm: ["Fill out all required fields"],
            reviewForm: ["Provide a rating", "Body cannot be blank"]
        }
    },
    session: { currentUserId: 1}
}

```