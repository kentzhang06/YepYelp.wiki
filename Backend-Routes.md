## HTML

* `GET/` `StaticPagesController#root`
## API Endpoints

### `users`
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `businesses`
* `GET /api/businesses` - returns relevant businesses (filtered by `data`/`params`)
* `GET /api/businesses/:id` - returns a business
* `POST /api/businesses` - creates a business

### `reviews`
* `GET /api/businesses/:business_id/reviews` - returns reviews for a specified business id
* `POST /api/businesses/:business_id/reviews` - creates a review for a specified business id
* `PATCH /api/businesses/:business_id/reviews/:review_id` - edits a review for a specified business id
* `DELETE /api/businesses/:business_id/reviews/:review_id` - deletes a review for a specified business id
