### Routes

## FrontEnd:
* `/` landing page
* `/login`
* `/signup`
* `/listings` - view all listings
* `/listings/:listingId` - show a listing
* `/listings/new` - create a listing
* `/bookings` - returns user's bookings


## HTML Routes:
`GET /` StaticPagesController#root

## API Endpoints:

### Users:
* `POST /api/users` - sign up

### Session:
* `POST /api/session` - login
* `DELETE /api/session` - logout 

### Listings:
* `GET /api/listings` - returns relevant listings
* `GET /api/listings/:id` - returns a listing
* `POST /api/listings` - creates a listing
* `DELETE /api/listings/:id` - remove a listing
* `PATCH /api/listings/:id` - edit a listing
* `POST /api/listings/:id/bookings` - create a booking
### Bookings:
* `GET /api/bookings` - returns user's bookings
* `GET /api/bookings/:id` - returns a booking
* `DELETE /api/bookings/:id` - remove a booking
* `PATCH /api/bookings/:id` - update a booking

### Reviews:
* `POST /api/listings/:listing_id/reviews` - create a review for a listing
* `DELETE /api/reviews/:id` - delete a review


