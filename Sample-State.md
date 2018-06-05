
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
    bookings: {
      1: {
        id: 1,
        checkIn: 6-02-2018,
        checkOut: 6-20-2018,
        propertyId: 5,
        userId: 3,
        pricePerDay: 40,
        pricePerStay: 720,
        isRefund: false,
        cancelDate: 05-31-2018,
        refundType: null,
      }
    }
    listing: {
      1: {
        id: 1,
        name: AppAcademyCampsite,
        description:"coding with smores",
        user_id: 5
        address:"825 Battery Street, San Francisco, CA",
        status:"Booked",
        activities: "Climbing, coding, cooking",
        elevation: 50,
        current_temperature: 90,
        review_id: [],
        photo_id: [1,2],
      }
    }
    listing_review: {
      1: {
        id: 1,
        listing_id: 10,
        review_id: 5,
      }
    }
    reviews: {
      1: {
        id: 1,
        date: 5-15-2017,
        user_id: 100,
        description: "best campsite ever"
      }
    }
     listing_photo: {
      1: {
        id: 1,
        listing_id: 15,
        review_id: 9
      }
    }

    photos: {
      1: {
        id: 1,
        user_id: 5,
        property_id: 2,
        uploaded_date: 5-27-2017,
        description:"roasting marshmellows",
      }
    }
  }

  ui: {
    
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