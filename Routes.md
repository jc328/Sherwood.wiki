## Routes

### Watchlist

> /temporaryAppName/list/:id

### Individual Company Stock

> /temporaryAppName/:id

### News

> /temporaryAppName/:id/news

***

> GET / - Homepage of Website

### Users

***


> GET '/users/:id' - Renders the account profile of the logged in user

> POST '/users/:id' - Adds a new user to the User database

> GET /users/signup - Renders the Sign Up Form for New Users


### Stocks

***

> GET /api/stocks - Returns all publicly traded stocks in the Stock database

> GET /stocks/:id - Returns a specific stock consumer looked for in the Search bar

> POST /stocks/add - Adds a new company to the Stock database

### Watch-List

***

> GET '/:id/watch-list' - Returns all created watch lists in the Watch List database for user

> GET '/watch-list/:id' - Returns consumer their specific watch list by ID

> GET '/watch-list/:id' - Returns a specific watch list from the Watch List Database

> GET '/watch-list/form/new-watch-list' - Adds a new watch list to the database

> POST '/watch-list/form/:id/add' - Adds a new watch list to the database

_References the Stocks and Users databases_

### Session

> POST /session - Login to Website

> DELETE /session - Logout of Website

> GET > /sws/login

> /temporaryAppName/logout



