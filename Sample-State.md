
```javascript
{
  entities: {
    users: {
      1: {
        id: 10,
        emailAddress: 'email@gmail.com',
        first_name: 'Melissa',
        last_name: 'Ho'
      }
    },
    user_booking: {
      1: {
        id: 1,
        user_id: 10,
        booking_id: 5,
      }
    },
    bookings: {
      1: {
        id: 1,
        checkIn: 6-02-2018,
        checkOut: 6-20-2018,
        totalPrice: 40,
        cancelDate: 05-31-2018,
        num_guest: 5
      }
    },
    booking_listing: {
      1: {
        id: 1,
        booking_id: 10,
        listing_id: 5,
      }
    },
    
    listings: {
      1: {
        id: 1,
        host_id: 5,
        name: AppAcademyCampsite,
        description:"coding with smores",
        address:"825 Battery Street, San Francisco, CA"
        daily_cost: 50
        max_guest: 5,
        lat: 37.7749,
        lng: 122.4194
        is_camping: true,
        allow_pets: false,
        is_wifi: true,
        is_toilets: true,
        is_showers: false,
        is_biking: true,
        is_fishing: false,
        is_paddling: false,
        is_horseback_riding: false,
        is_surfing: true,
        is_climbing: true
        elevation: 50,
        check_in_after: "4:00",
        check_in_before: "12:00",
        icon_url: "www.google.com/campsite.image"
      }
    },
    listing_review: {
      1: {
        id: 1,
        listing_id: 10,
        review_id: 5,
      }
    },
    user_review: {
      1: {
        id: 1,
        user_id: 10,
        review_id: 5,
      }
    },
    reviews: {
      1: {
        id: 1,
        date: 5-15-2017,
        description: "best campsite ever"
      }
    },
     listing_photo: {
      1: {
        id: 1,
        listing_id: 15,
        photo_id: 9
      }
    },
    user_photos: {
      1: {
        id: 1,
        user_id: 10,
        photo_id: 5,
      }
    },
    photos: {
      1: {
        id: 1,
        uploaded_date: 5-27-2017,
        description:"roasting marshmellows",
      }
    }
  },

  ui: {
    filters: {...},
    modal: 
  },

  errors: {
    login: ["Invalid login credentials"]
  },

  session: {
    currentUser: {
      id: 3,
      email_address: "email@gmail.com",
      first_name "Melissa",
      last_name "Ho",
    }
  }
}
```