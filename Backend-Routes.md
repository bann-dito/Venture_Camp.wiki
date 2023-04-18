# Backend Routes

## HTML
* `GET /` - StaticPagesController#FrontendIndex
***

## API Endpoints

### `Users`
* `POST /api/users/` - Sign Up

### `Session`
* `POST /api/session/` - Login
* `DELETE /api/sessoin/` - Logout

### `Listings`
* `GET /api/listings` - Returns index of all listings and details
* `GET /api/listings/:id` - Returns the specific listing details by ID
* `POST /api/listings` - Create a listing 
* `PATCH /api/listings/:id` - Updates the specific listing details by ID
* `DELETE /api/listings/:id` - Deletes the specific listing and its details by ID

### `Bookings`
* `GET /api/listings/:listings_id/bookings/:id` - Returns details of the bookings for the listing of that ID
* `POST api/listings/:listings_id/bookings` - Creates booking on the specific listing ID
* `PATCH /api/listings/:listings_id/bookings/:id` - Updates booking on the specific listing ID
* `DELETE /api/listings/:listings_id/bookings/:id` - Delete the booking on the specific listing ID

### `Reviews`
* `POST /api/listings/:listings_id/reviews` - Creates review for specific listing ID
* `PATCH /api/listings/:listings_id/reviews` - Updates review for specific listing ID
* `DELETE /api/listings/:listings_id/reviews` - Deletes review for specific listing ID