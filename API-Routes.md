List of backend api routes used to update a user's portfolio, watchlist, and account.

***

## Portfolio
* BUY: `PUT /portfolio/:team_id`
* SELL: `DELETE /portfolio/:team_id`

## Watchlist
* ADD: `PUT /watchlist/:team_id`
* REMOVE: `DELETE /watchlist/:team_id`

## Account
* UPDATE: `PUT /account/:id`
* DELETE: `DELETE /account/:id` 
