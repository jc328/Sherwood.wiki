### Home

***

> GET / - Homepage of Website

### Users

***

> GET /api/users -Returns all users in the User database

> GET /api/users/:id - Returns a specific user in the User database

> POST /users/:id - Adds a new user to the User database

### Stocks

***

> GET /api/stocks - Returns all publicly traded stocks in the Stock database

> GET /api/stocks/:id - Returns a specific stock in the Stock database

> POST /stocks/add - Adds a new company to the Stock database

### Watch-List

***

> GET /api/watch-list - Returns all custom watch lists in the Watch List database

> GET /api/watch-list/:id - Returns a specific watch list from the Watch List Database

> POST /watch-list/add - Adds a new watch list to the database

References the Stocks and Users databases

### Session

> POST /session - Login to Website

> DELETE /session - Logout of Website

