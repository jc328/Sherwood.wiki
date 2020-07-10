## Routes

***

### Homepage

> GET / - Renders the Homepage of Website

### Users

***

> GET '/users/:id' - Renders the account profile of the logged in user

> POST '/users/:id' - Adds a new user to the User database

> GET /users/signup - Renders the Sign Up Form for New Users


### Stocks

***

> GET /api/stocks - Returns all publicly traded stocks in the Stock database

> GET /stocks/:id - Returns a specific stock consumer looked for in the Search bar

> POST /stocks/add - Adds a new company to the Stock database *** Users shouldn't be able to add companies

> GET /stocks/:id/news - Returns the most recent news for the currently chosen company

### Watch-List

***

> GET '/:id/watch-list' - Returns all created watch lists in the Watch List database for user

> GET '/watch-list/:id' - Returns user their specific watch list by ID

> GET '/watch-list/form/new-watch-list' - Adds a new watch list to the database

> POST '/watch-list/form/:id/add' - Adds a new stock to the watch list

> POST '/watch-list/form/:id/remove' - Removes a stock to the watch list

_References the Stocks and Users databases_

### Session

***

> POST /session - Login to Website Session Added to Session Database

> DELETE /session - Logout of Website Session Removed from Session Database

> GET /login - Renders the Login Page of the Website

> POST /logout - Should redirect user back to the Login page (res.redirect('/login');



