# Backend Routes

## HTML
* `GET /` - StaticPagesController#FrontendIndex
***

## API Endpoints

### `Users`
* `POST /api/users/` - Sign Up

### `Session`
* `GET api/session/` - Restore Session
* `POST /api/session/` - Login
* `DELETE /api/sessoin/` - Logout

### `Listings`
* `GET /api/listings` - Returns index of all listings and details
* `GET /api/listings/:id` - Returns the specific listing details by ID, in addition, pulls related bookings and reviews

### `Bookings`
* `GET /api/bookings/` - Returns details of the bookings for the current user 
* `POST api/bookings` - Creates booking on the specific listing ID
* `PATCH /api/bookings/:id` - Updates booking on the specific listing ID
* `DELETE /api/bookings/:id` - Delete the booking on the specific listing ID

### `Reviews`
* `POST /api/reviews` - Creates review for specific listing ID
* `PATCH /api/reviews/:id` - Updates review for specific listing ID
* `DELETE /api/reviews/:id` - Deletes review for specific listing ID