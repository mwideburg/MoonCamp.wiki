## HTML

* `GET /StaticPagesController#root`

## API EndPoints

### Users
* `GET /api/users` - Sign In
* `POST /api/user` - Sign Up
* `PATCH /api/user/:id` - Edit user info

### Session
`POST api/session` - log in
`DELETE api/sessions` - log out

### Spots
* `GET /api/spots` - Show all spots with search capability
* `GET /api/spots/:id` - show page for individual spots
* `POST /api/host/id/spots `- Host can create a spot
* `PATCH /api/host/id/spots/:id` - Host can edit spot
* `DELETE /api/host/spots/spots/:id` - Host can delete spot

### Bookings
* `GET /api/userId/bookings` - index page for individual users bookings
* `GET /api/userId/bookings/:id` - show page for individual users bookings
* `GET /api/hostId/bookings` - index page for individual hosts bookings
* `GET /api/hostId/bookings/:id` - show page for individual hosts bookings
* `POST /api/bookings` - Bookings can be created
* `PATCH /api/userId/bookings/:id` - User can edit booking
* `DELETE /api/userId/bookings/:id` - User can delete booking

### Reviews
* `GET /api/spots/:spot_id/reviews` - show page for individual spots reviews 
* `POST /api//userId/spots/:spot_id/reviews` - create a review
* `PATCH /api/userId/spots/:spot_id/reviews/:id` - Edit a review
* `DELETE /api/userId/spots/:spot_id/reviews/:id` - Delete Review


Reviews will be rendered on each spot, however, It would be nice to see individual parent reveiws with comments so we will have a GET for a show page.
