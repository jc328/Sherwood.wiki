## Add and Manipulate Stocks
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

## CRUD for Adding Stocks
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
## WatchList
### CREATE
* Utilize Search Bar, click on stock
* On stock landing page, option to "**Add Watch List**" 
  * should populate on Dashboard if clicked
  * should change button to "**Remove from Watchlist**"

### DELETE
* Should remove from dashboard if "**Remove from watchlist**" is clicked


