## Frontend Routes and Components

Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/` (when logged out)
  * `Splash`
* `/` (when logged in)
  * `Dashboard`
    * `PortfolioChart`
    * `Sidebar`
      * `OwnedStocks`
      * `Watchlist`
  * `NewsList`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
+ `/stocks/stock_symbol`
  + `StockChart`
  + `Sidebar`
    + `StockForm`