# Robinhoop MVP List
Robinhoop is a clone of the stock management site Robinhood. Robinhoop uses NBA data to assign a monetary value to teams based off of their win-loss record. Users can create an account and begin building and tracking their portfolio.
***


## 1. Dashboard + Portfolio
* The user's Portfolio is presented to user on the Dashboard page when they are logged in.
   - Dashboard will include the user's information and portfolio.
   - Users can add and remove Teams from their portfolio via toggling an icon/button on the Team's details.
## 2. Team Details
* Stock/Team Details will include:
   - Team Name and Conference
   - Current Monetary Value (CMV)
   - Indicator, color and marker indicating whether or not team has increased or decreased in value.
      - Red and Down Arrow = decrease
      - Green and Up Arrow = increase
   - There should also be three actions I can perform:
      - Buy stocks by filling out the form, indicating the number of stocks I want to buy.
         - When I do this I should remain on the Team details page and not be redirected to `/portfolio`.
      - Click a button to add the Team to my watchlist.
         - When I do this I should remain on the Team details page and not be redirected to `/watchlist`.
      - Click a button to exit the Team details and return to the `/buy` page.
## 3. Watchlist
* The user's Watchlist will be accessible via the navigation.
   - The watchlist will display the Team's details in a similar manner to the user's dashboard.
   - Users can add and remove Teams from their Watchlist via toggling an icon/button on the Team's details.
## 4. Stock Search
* A search form will exist in the navigation.
   - By entering a Team's name, a conference name, and/or other applicable tags, a user will receive a list of Teams that match the searched tag.

# Bonus

## 5. Buy/Sell Stock
* Robinhoop will implement it's own monetary/credit system.
   - With the money/credit available on the site, users can purchase "stock" in a Team.
   - Users will also be able to sell their stock in a Team in exchange for money/credits.