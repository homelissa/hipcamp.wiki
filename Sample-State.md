
```javascript
{
  entities: {
    users: {
      1: {
        id: 10,
        emailAddress: 'email@gmail.com',
        firstName: 'Melissa',
        lastName: 'Ho'
      }
    },
    userBooking: {
      1: {
        id: 1,
        userId: 10,
        bookingId: 5,
      }
    },
    bookings: {
      1: {
        id: 1,
        checkIn: 6-02-2018,
        checkOut: 6-20-2018,
        totalPrice: 40,
        cancelDate: 05-31-2018,
        numGuest: 5
      }
    },
    bookingListing: {
      1: {
        id: 1,
        bookingId: 10,
        listingId: 5,
      }
    },
    
    listings: {
      1: {
        id: 1,
        hostId: 5,
        name: AppAcademyCampsite,
        description:"coding with smores",
        address:"825 Battery Street, San Francisco, CA"
        dailyCost: 50
        maxGuest: 5,
        lat: 37.7749,
        lng: 122.4194
        isCamping: true,
        allowPets: false,
        isWifi: true,
        isToilets: true,
        isShowers: false,
        isBiking: true,
        isFishing: false,
        isPaddling: false,
        isHorsebackRiding: false,
        isSurfing: true,
        isClimbing: true
        elevation: 50,
        checkInAfter: "4:00",
        checkInBefore: "12:00",
        iconUrl: "www.google.com/campsite.image"
      }
    },
    listing_review: {
      1: {
        id: 1,
        listingId: 10,
        reviewId: 5,
      }
    },
  
    reviews: {
      1: {
        id: 1,
        userId: 5,
        date: 5-15-2017,
        description: "best campsite ever"
      }
    },

     listingPhotos: {
      1: {
        id: 1,
        listingId: 15,
        imgUrl: './images/camp.jpg'
        order: 1
      }
    },
    
    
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