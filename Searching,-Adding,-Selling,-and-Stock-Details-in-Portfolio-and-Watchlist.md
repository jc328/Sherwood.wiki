## Robinhood’s Asset/Stock search allows a user to search with keywords in the categories of:
* Stocks (by “full name” or “abbreviation”).
* Cryptocurrencies.
* Collections (collections of related stock such as “cats” or “renewable energy generation”)

As users begin to input search characters, a drop down window of related keywords is provided. Suggested keywords are organized by category and as characters are entered all equivalent characters in suggested keywords are made green.

***

## **Stock Details Page**
### Core Features
* Real-time line graph displaying the current price and historical price for the current stock
  * Adjustable across different date ranges (current day, 1 week, 1 month, 3 months, 1 year, and 5 years)
  * View the price on a particular time or day by hovering over the line graph
  * _Bonus:_ Show number of users that own the current stock and analyst ratings
  * _Bonus:_ Expandable view with more precise information regarding price history and volume
* Sidebar for buying/selling the current stock
  * If the user is not signed in then it will encourage signing up or logging in to trade
  * Users that are signed in can use this sidebar to buy/sell the current stock
  * Add the stock to a user's watchlist
  * _Bonus:_ Allow users to make different order types (ex. limit order, stop loss order, stop limit order)
* Company info and related stock information and news
  * Offers short description on the company and general information such as the CEO, number of employees, and headquarters
  * Expandable to show specific markers of the stock such as highs/lows for price and market cap
  * _Bonus:_ Continue to show analyst ratings, relevant current news articles, and similar stocks


***

## **Add and Manipulate Stocks**
### Create 
Process Flow
* Utilize Search Bar, click on stock
* Enter amount of shares
* Click Review Order
  * Message updates with Estimated Costs
    * Buy Button Appears
    * Edit button appears
  * Error, Rejects, not enough funds

### Read
* Purchased stock added to dashboard
* Value of account changes
* Stock should be clickable

### Update
* Sell Stock
  * Click Review Order
    * Message updates with Estimated Costs
      * Sell Button Appears
      * Edit button appears
  * Error, Rejects: no sufficient stocks

### Delete
* If stock quantity decreases to 0
  * It should delete the stock from dashboard

***

## **CRUD for Adding Stocks**
## C Create
### We create a new record(row) in the database by
* Utilizing the “build” method to add the values that match the columns of the database.
* Calling the “save” method on the Stock class specified for the stocks...
## R Read
* We read a record of our database, utilizing the Primary Key(id) with the below function. Reading by PK is most common since no row will have the same 2 id’s, as they are unique.
## U Update
### We update a record of our database by
* Locating the row that we want to update
* Applying the update to the tableName.rowName = ‘updated’
* Saving the update using the save method. ( tableName.save() )
* Finally, using the close() method to end the Sequelize Update
## D Destroy
### We can destroy a database record by
* Finding the record by PK(id) and storing it in a variable
* Calling the destroy() method on that record
* Finally, closing out the action with the close method().

***
## **Stock WatchList**
### CREATE
* Utilize Search Bar, click on stock
* On stock landing page, option to "**Add Watch List**" 
  * should populate on Dashboard if clicked
  * should change button to "**Remove from Watchlist**"

### DELETE
* Should remove from dashboard if "**Remove from watchlist**" is clicked


