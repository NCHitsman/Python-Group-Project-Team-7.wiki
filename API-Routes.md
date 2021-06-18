This is a list of the backend API routes and methods used to update a user's portfolio, watchlist, and account, in keeping with CRUD operations.

***

## Portfolio
* DISPLAY: `GET /user_shares/:user_id`
* BUY: `PUT /user_shares/:team_id`
* SELL: `DELETE /user_shares/:team_id`

## Buy
* DISPLAY: `GET /buy`

## Team Details:
* DISPLAY: `GET /buy/:team_id`

## Watchlist
* DISPLAY: `GET /watchlist/:user_id`
* ADD: `PUT /watchlist/:team_id`
* REMOVE: `DELETE /watchlist/:team_id`

## Account
* DISPLAY: `GET /account/:id`
* UPDATE: `PUT /account/:id`
* DELETE: `DELETE /account/:id` 
