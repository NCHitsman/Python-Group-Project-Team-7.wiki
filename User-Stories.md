# Robinhoop User Stories


## Landing page: not logged in
When I'm on the `/` page:
* I should be prompted to login to my account or signup for an account.
* When I click "Login" I should be taken to `/login`, where I can input my information to log in to my account.
   - Required information to login to my account should be:
      - Username
      - Password
      - Or I should have the option to login as a demo user without credentials.
* If I click "Sign Up" I should be taken to `/join` where I can input my information to create an account.
   - Required information to create my account should be:
      - Email
      - Username
      - Password
      - Confirm Password
* After either I login or create an account, I should then be redirected to my portfolio (`/`).

## Landing page: logged in
When I'm on the `/` page:
* I should see my portfolio information:
   - My user name
   - A table listing the Teams I have shares in, and how many shares I own in each Team.
   - I should have an option to sell the stocks I own in my Teams.
      - I should be able to sell the stock by clicking the "Sell" button.
      - Upon a successful sell of stock, I want to remain on my portfolio page.
* I should also see a navigation bar with the options to:
   - Buy stocks in Teams. (`/buy`)
   - Search for a specific Team to buy stocks in. (`/search/#{search-term}`)
   - View my Watchlist. (`/watchlist`)
   - Edit my account. (`/edit-account`)
   - Logout (`/logout`)

## The Buying page
When I go to the `/buy` page:
* I should be presented with a list of Teams that are available to purchase stock in.
* Each Team should have the information necessary for me to identify the team:
   - Team name
   - Team abbreviation
   - Conference the Team plays in
   - Number of shares available 
   - Price per share
   - Each Team should also have a button linking me to their details page.

## The Team Details
When I go to the `/buy/:team_id` page:
* I should be presented with the same Team details/information I saw on the `/buy` page.
* I should also be give three options:
   - A "BUY" form to purchase stock.
      - This form should allow me to specify the number of stock I wish to purchase in the Team.
   - A "WATCH" button that allows me to add the team to my Watchlist.
      - When I click this button, I want to remain on the `/buy/:team_id` page.
   - An "Exit" button that will return me to the `/buy` page.
   
## My Watchlist
When I go to my `/watchlist`:
* I should see a list of Teams I have added to my Watchlist.
* Each Team should have the option for me to either buy stock in the Team, or remove the Team from my Watchlist.

## Edit Account
When I go to `/edit-account`:
* I should be presented with my account information.
* My information should be presented in a form that I can edit.
* When I submit the form with my account edits, my account should update and I should be redirected to my portfolio (`/`).

## Logout
When I click `/logout`:
* When I click to "Logout", I should be logged out of my account and redirected to the Landing page (`/`). I should view the Landing page as a user who is not logged in.