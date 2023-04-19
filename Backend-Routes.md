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
* `GET /api/listings/:id` - Returns the specific listing details by ID

### `Bookings`
* `GET /api/listings/:listings_id/bookings/:id` - Returns details of the bookings for the listing of that ID
* `POST api/listings/:listings_id/bookings` - Creates booking on the specific listing ID
* `PATCH /api/listings/:listings_id/bookings/:id` - Updates booking on the specific listing ID
* `DELETE /api/listings/:listings_id/bookings/:id` - Delete the booking on the specific listing ID

### `Reviews`
* `POST /api/listings/:listings_id/reviews` - Creates review for specific listing ID
* `PATCH /api/listings/:listings_id/reviews` - Updates review for specific listing ID
* `DELETE /api/listings/:listings_id/reviews` - Deletes review for specific listing ID