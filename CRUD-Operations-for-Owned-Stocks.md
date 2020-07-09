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


