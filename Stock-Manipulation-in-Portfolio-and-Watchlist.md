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


***

***
> ## Deprecated Feature List, Clean Up

Quick display of most pertinent information for the user

### (navbar)
Core Features
* [Search Bar](https://github.com/jc328/TeamProject/wiki/Information-and-specs-on-the-search-element)
  * Should Search all Stock Indexes
  * Should be able to [Add or Sell Stocks](https://github.com/jc328/TeamProject/wiki/Adding-and-Manipulating-Stocks-in-Portfolio)
    * [CRUD Operations for owned Stocks](https://github.com/jc328/TeamProject/wiki/CRUD-Operations-for-Owned-Stocks)
  * Should be able to add or remove stock from [Watchlist ](https://github.com/jc328/TeamProject/wiki/Add-or-Remove-from-Watchlist) 
* Free Stocks
  * Growth Program landing page (potential bonus item)
* Portfolio
  * Refresh dashboard, or redirects to dashboard 
* Cash
  * Cash Balance, Margin Balance, Interest Earned
* Messages
  * Account Messages Dropdown
* Account
  * Account Dropdown

### (Account Info, leftbox)
Core Features
* Total Account Value
* How much it increased today
* Account value Chart
* Displayed over 1Day, 1Week, 1Month, 3Months, 1Year, and All

### (Stock Information, right box, fixed)
Core Features
* Owned Stocks
* > Name, Chart, Value, Value Change
* Cryptocurrencies
* > Name, Chart, Value, Value Change
* Watchlist
* > Name, Chart, Value, Value Change

###  (News, left bottom box)
Core Features
Bubbled news items
Sorted by Popularity

### News 
Relevant news for the users
> Title, blurb, image (right)

[Dashboard Photo](https://photos.app.goo.gl/TjmeC53QPA8Vkm1d7)


***

## Asset/Stock Detail

* Search Bar(Left)
* Navigation Bar(Right)
* Graph of the Stock Activity By Day, Week, Month, Year(s)
* The Ability to buy or Sell More of that Stock(Sticky Sidebar)
* Insight into the background of the business(About Section)
* Articles of the company in the news(News Section)
* Stock Rating Section(Analyst Ratings)
* Earnings By Quarter (Graph)
* History of the Stock Since Purchased
* Related Stocks Bought In Conjunction With The Stock Being Viewed (Bottom of Page)

***


## Watchlist

* Name(User Generated) of The List
* A table of stocks being watched by the user
* Columns-Name, Symbol, Price, Today, Market Cap
* The ability to delete a stock(button(x) to the right of the stock
* Sidebar of Stocks Currently Owned By User
* List display below the stocks currently owned by user


***


## Asset/Stock Search

* Search bar at the top of page
* Dropdown opens up with potential stock choices as user searches for the stock that they want to look at


***


* **Login Page**

The Login Page is the first page that is displayed as the user enters the Robinhood website...


* **Heroku Hosted Website**

We will be utilizing Heroku to deploy this project.

* **Database - Sequelize**

We will incoroporate our knowledge of Sequelize for the database...