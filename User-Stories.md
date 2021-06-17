# Robinhoop User Stories
***


## Landing page when not logged in
* When I'm on the `/` page:
   - I should be prompted to login to my account or signup for an account.
   - When I click "Login" I should be taken to `/login`, where I can input my information to log in to my account:
      - Username and password.
   - If I click "Sign Up" I should be taken to `/signup` where I can input my information to create an account:
      - Email, username, and password.
   - After either I login or signup, I should then be redirected to my `portfolio`.

## Landing page when logged in
* When I'm on the `/` page:
   - I should see my portfolio information:
      - My user name
      - A table listing the Teams I have shares in, and how many shares I own in each Team.
      - I should have an option to sell the stocks I own in my Teams.
   - I should also see a navigation bar with the options to:
      - Buy stocks in Teams. (`/buy`)
      - Search for a specific Team to buy stocks in. (`/search/#{search-term}`)
      - View my Watchlist. (`/watchlist`)
      - Edit my account. (`/edit-account`)
      - Logout (`/logout`)

## The Buying page
* When I go to the `buy` page:
   - I should be presented with a list of Teams that are available to purchase stock in.
   - Each Team should have the information necessary for me to identify the team:
      - Team name
      - Team abbreviation
      - Conference the Team plays in
      - Number of shares available 
      - Price per share
   - Each Team should also have one button for me to purchase stock, and another button for me to add the Team to my Watchlist.
   
## My Watchlist
* When I go to my `/watchlist`