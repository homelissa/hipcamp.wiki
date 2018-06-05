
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
    }
    user_booking: {
      1: {
        id: 1,
        user_id: 10,
        booking_id: 5,
      }
    }
    bookings: {
      1: {
        id: 1,
        listing_id: 5,
        checkIn: 6-02-2018,
        checkOut: 6-20-2018,
        pricePerDay: 40,
        isRefund: false,
        cancelDate: 05-31-2018
      }
    }
    booking_listing: {
      1: {
        id: 1,
        booking_id: 10,
        listing_id: 5,
      }
    }
    user_listing: {
      1: {
        id: 1,
        user_id: 10,
        listing_id: 5,
      }
    }
    listing: {
      1: {
        id: 1,
        user_id: 15,
        name: AppAcademyCampsite,
        description:"coding with smores",
        address:"825 Battery Street, San Francisco, CA",
        num_guest: 4,
        lat: 37.7749,
        lng: 122.4194
        activities: "Climbing, coding, cooking",
        elevation: 50
      }
    }
    listing_review: {
      1: {
        id: 1,
        listing_id: 10,
        review_id: 5,
      }
    }
    user_review: {
      1: {
        id: 1,
        user_id: 10,
        review_id: 5,
      }
    }
    reviews: {
      1: {
        id: 1,
        user_id: 100,
        date: 5-15-2017,
        description: "best campsite ever"
      }
    }
     listing_photo: {
      1: {
        id: 1,
        listing_id: 15,
        photo_id: 9
      }
    }
    user_photos: {
      1: {
        id: 1,
        user_id: 10,
        photo_id: 5,
      }
    }
    photos: {
      1: {
        id: 1,
        user_id: 5,
        uploaded_date: 5-27-2017,
        description:"roasting marshmellows",
      }
    }
  }

  ui: {
    filters: {...},
    modal: 
  }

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