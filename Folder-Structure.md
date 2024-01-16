## Internals folder
Contains the different applications in the web app.

Ex: The account folder contains the "api" routers to create, setup, delete, etc ... and controllers that create the functions that the router will call on a get request.

The only different folder is the model and pages folder, where in the model folder we make queries to the database, setup the database, and connect to the database. Inside the pages folder contains the routes to the pages.

The public folder contains all the html templates, including the css and if needed js.

### Public folder
Contains the html templates with css and js.

The templates folder contains the reusable components, ex, header, footer, sign in/out, etc...

The views folder generally contains non-reusable components, so only html that is page specific