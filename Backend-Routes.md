## HTML

* `GET /StaticPagesController#root`

## API EndPoints

### Users
* `GET /api/users` - Sign In
* `POST /api/user` - Sign Up

### Session
`POST api/session` - log in
`DELETE api/sessions` - log out

### Bookings
* `GET /api/bookings/:id` - show page for individual users bookings
* `POST /api/bookings` - Host can create a booking
* `PATCH /api/bookings/:id` - Host can edit booking
* `DELETE /api/bookings/:id` - Host can delete booking


### Spots
* `GET /api/spots` - Show all spots with search capability
* `GET /api/spots/:id` - show page for individual spots
* `POST /api/spots `- Host can create a spot
* `PATCH /api/spots/:id` - Host can edit spot
* `DELETE /api/spots/:id` - Host can delete spot

### Reviews
* `GET /api/spots/:spot_id/reviews` - show page for individual spots reviews 
* `POST /api/spots/:spot_id/reviews` - create a review
* `PATCH /api/spots/:spot_id/reviews/:id` - Edit a review
* `DELETE /api/spots/:spot_id/reviews/:id` - Delete Review


Reviews will be rendered on each spot, however, It would be nice to see individual parent reveiws with comments so we will have a GET for a show page.
