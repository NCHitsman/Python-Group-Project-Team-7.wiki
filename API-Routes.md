List of backend API routes used to update a user's portfolio, watchlist, and account.

***

## Portfolio
* DISPLAY: `GET /user_shares/:user_id`
* BUY: `PUT /user_shares/:team_id`
* SELL: `DELETE /user_shares/:team_id`

## Watchlist
* DISPLAY: `GET /watchlist/:user_id`
* ADD: `PUT /watchlist/:team_id`
* REMOVE: `DELETE /watchlist/:team_id`

## Account
* DISPLAY: `GET /account/:id`
* UPDATE: `PUT /account/:id`
* DELETE: `DELETE /account/:id` 
