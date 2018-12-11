## MVP List

Everdeen, a Robinhood clone, is a pseudo-investing application that allows users to practice buying and selling stocks with no risk involved.

Below are my proposed minimum viable product for each day of this 10-day endeavor.
***
### 1. Authentication (12/11/2018 -- 2 days)
  * Users can create a new account
    * Users are logged in immediately after a successful signup
  * Users can log in and log out
  * Users can use a guest/demo login to tour the website
  * Users cannot use certain features without logging in, i.e. buying or selling shares of stock
  * Helpful errors are displayed when the user makes an invalid attempt at signing up or logging in
***
### 2. Deploy to Heroku (12/13/2018 -- same day)
***
### 3. Dashboard and Portfolio (12/13/2018 -- 2 days)
  * Logged in users have a private dashboard
    * The dashboard contains a chart that shows the user's current portfolio value and previous portfolio values
  * The sidebar contains the user's owned stocks and stock watchlist
  * Users have a newsfeed, which displays a number of recent stock-related articles on the bottom of the page
  * Adequate and appropriate seeds to demonstrate the feature
  * Smooth, bug-free navigation
  * Adequate styling
***
### 4. Stock Detail (12/15/2018 -- 2 days)
  * Stocks have an info/show page
    * The info/show page contains a chart that shows a stock's price over time
    * Stock prices reflect real-time data
    * The stock's company and related info is shown beneath the stock chart
  * The newsfeed is updated to show articles related to the stock's company or industry
  * Adequate and appropriate seeds to demonstrate the feature
  * Smooth, bug-free navigation
  * Adequate styling
***
### 5. Stock Transactions and Watches (12/17/2018 -- 2 days)
  * Users can add and remove stocks from their watchlist
    * Users can add and remove the same stock repeatedly with minimal or no delay
  * Users can buy and sell shares of stock
    * The user's available buying power is displayed on every transaction
    * The estimated cost is recomputed and shown each time the user changes the number of shares
    * Users cannot buy more shares than their current buying power allows
    * Users cannot sell more shares than they currently own
    * Helpful errors are displayed when the user attempts an invalid transaction
  * Adequate and appropriate seeds to demonstrate the feature
  * Smooth, bug-free navigation
  * Adequate styling
***
### 6. Stock Search (12/19/2018 -- 1 day)
  * Users can look up stocks through the search bar
    * Matched results are listed beneath the search bar as the user types
      * Results are clickable and lead the user to a stock's info/show page
    * The user is directed to the first matched stock's info/show page upon hitting `enter` (default behavior)
  * Adequate and appropriate seeds to demonstrate the feature
  * Smooth, bug-free navigation
  * Adequate styling
***
### 7. Production README (12/20/2018 -- 0.5 days)
***
### 8. Extra features, if time permits
  * Add odometer-like animation for price changes
  * Cryptocurrency tab (with fancy styles and all)
  * Dark theme