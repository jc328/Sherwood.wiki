## Front End Routes

### Home

> /heroku/temporaryAppName

### Sign Up

> /temporaryAppName/signup

### Login

> /temporaryAppName/login

### Logout

> /temporaryAppName/logout

### Watchlist

> /temporaryAppName/list/:id

### Individual Company Stock

> /temporaryAppName/:id

### News

> /temporaryAppName/:id/news

***

### Backend Routes


> GET / - Homepage of Website

### Users

***

> GET /api/users -Returns all users in the User database

> GET /users/:id - Returns the consumer to their account page

> GET /api/users/:id - Returns a specific user in the User database

> POST /users/:id - Adds a new user to the User database

### Stocks

***

> GET /api/stocks - Returns all publicly traded stocks in the Stock database

> GET /api/stocks/:id - Returns a specific stock in the Stock database

> GET /stocks/:id - Returns a specific stock consumer looked for in the Search bar

> POST /stocks/add - Adds a new company to the Stock database

### Watch-List

***

> GET /api/watch-list - Returns all custom watch lists in the Watch List database

> GET /watch-list/:id - Returns consumer their specific watch list by ID

> GET /api/watch-list/:id - Returns a specific watch list from the Watch List Database

> POST /watch-list/add - Adds a new watch list to the database

_References the Stocks and Users databases_

### Session

> POST /session - Login to Website

> DELETE /session - Logout of Website

