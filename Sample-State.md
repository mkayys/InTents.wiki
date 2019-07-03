```javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                first_name: 'Meg',
                last_name: 'Benzel',
                email: 'mben@hb.com'
            },
            2: {
                id: 2,
                first_name: 'Selam',
                last_name: 'Weldu',
                email: 'swel@aa.io'
            },
            3: {
                id: 3,
                first_name: 'Kavya',
                last_name: 'Kumar',
                email: 'kkuma@aa.io'
            },
        },
        spots: {
            7: {
                id: 7,
                location_name: 'Zion National Park',
                address: '1 Zion Park Blvd, Springdale, UT 84767',
                description: 'experience wilderness in a narrow slot canyon',
                price: 87,
                availability: true
            },
            12: {
                id: 7,
                location_name: 'Lake Tahoe',
                address: '3411 Lake Tahoe Blvd, South Lake Tahoe, CA 96150',
                description: 'beautiful beaches and a taste of California and Nevada'
                price: 80, 
                availability: true
            },
            15: {
                id: 15,
                location_name: 'Alcatraz',
                address: 'San Francisco, CA 94133',
                description: 'because why not?',
                price: 50,
                availability: false
            }
        },
        bookings: {
            2: {
                id: 2,
                guestId: 2,
                checkInDate: 2019-03-04,
                checkOutDate: 2019-03-10,
                spotId: 12,
                price: 80,
                numGuests: 5
            },
            5: {
                id: 5,
                guestId: 1,
                checkInDate: 2019-06-20,
                checkOutDate: 2019-06-21,
                spotId: 7,
                price: 87,
                numGuests: 2
            }
        },
        reviews: {
            1: {
                id: 1,
                guestId: 2,
                bookingId: 2,
                comment: 'one of the worst experiences because the grounds were really muddy, hard to pitch a tent'
            },
            3: {
                id: 3,
                guestId: 1,
                bookingId: 5,
                comment: 'beautiful but plan on booking ahead of time because it gets busy; wish we could stay longer'
            }
        }
    },
    errors: {
        login: ['Incorrect username/password'],
        signup: ['username is already taken', 'password has to be at least 6 characters']
    },
    session: { currentUserId: 1 }

}