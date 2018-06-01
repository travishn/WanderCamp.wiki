# Sample State

```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        first_name: 'Travis',
        last_name: 'Nguyen',
        username: 'travishn',
        zip_code: 92130,
        img_url: "./images/travishn.png",
        listing_reservation_ids: [8]
      },
      2: {
        id: 2,
        first_name: 'Bob',
        last_name: 'Chillen',
        username: "hipsterdude",
        zip_code: 94704,
        img_url: "./images/hipsterdude.png",
        listing_reservation_ids: [7]
      }
    },

    listings: {
      7: {
        id: 7,
        host_id: 1,
        listing: 'Joshua Tree',
        description: 'Enjoy a night tent camping under the stars with your family and friends',
        check_in: 'After 2PM',
        check_out: 'Before 11AM',
        cancellation_policy: 'Flexible',
        pets_allowed: true,
        terrain: "Mountain",
        price: 50,
        capacity: 4,
        type: "Camping",
        activity_ids: [1, 2, 3, 4],
        listing_photo_ids: [1, 4, 3],
        listing_review_ids: [2, 4, 6],
        listing_reservation_ids: [1,3,7]
      },

      8: {
        id: 8,
        host_id: 2,
        listing: 'My Beach House',
        description: 'Off the coast of crystal cove, come chill to your hearts content in this glamorous beach house',
        check_in: 'After 2PM',
        check_out: 'Before 11AM',
        cancellation_policy: 'Moderate',
        pets_allowed: false,
        terrain: "Beach",
        price: 150,
        capacity: 4,
        type: "Glamping",
        activity_ids: [2, 4, 7, 8],
        listing_photo_ids: [9, 14, 17, 23, 26],
        listing_review_ids: [1, 3, 5],
        listing_reservation_ids: [8, 9]
      }
    },

    // Required joins table?? Many to many relationship
    activities: {
      1: {
        id: 1,
        listing_id: 2,
        activity: 'Swimming'
      }
    },

    listing_photos: {
      9: {
        id: 9,
        listing_id: 2,
        img_url: './images/crystal_cove.png'
      }
    },

    reviews: {
      6: {
        id: 6,
        listing_id: 7,
        author_id: 2,
        body: "Had an awesome time with my brothers!"
        created_at: "12:34:56 05/30/2018"
      }
    },

      // can look at cats99 to see how to deal with reservation conflicts with existing reservations
      reservations: {
        13: {
          id: 13,
          listing_id: 8,
          guest_id: 1,
          start_date: 06/01/2018,
          end_date: 06/03/2018,
          num_guests: 3
        }
      }
    }

  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    createReview: ["Comment cannot be blank"],
    createReservation: ["Please select proper check-in and check-out dates"]
  },
  session: { id: 57 }
  }
}
```