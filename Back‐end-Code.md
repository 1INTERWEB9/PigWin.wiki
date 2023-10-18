

# Back-end Code

## Main.js
    const express = require("express"); const bodyParser = require("body-parser");
The first two lines of code require the `express` and `body-parser` modules. Express is a popular web framework for Node.js, and body-parser is a middleware that allows us to parse the body of incoming requests.

    const app = express(); 
    app.set("port", 3000);
The next two lines of code initialize an Express application and set the port that it will listen on. In this case, the application will listen on port 3000.

    app.use(express.json()); 
    app.use(bodyParser.json());
The next two lines of code initialize and register the Express and body-parser JSON middleware. This middleware will parse the body of incoming requests that are encoded in JSON.

    app.listen(app.get("port"), () => { 
    console.log(`Server online:http://localhost:${app.get("port")}`); 
    });
The next line of code starts the Express application and listens for incoming requests on the specified port. When the application starts up, it will log a message to the console indicating that it is online.

    app.use("/query", require("./routes/queriesRoutes"));
The next line of code imports the `queriesRoutes` module and registers it as a route. This means that any requests to the `/query` endpoint will be handled by the `queriesRoutes` module.

    app.use((req, res) => { 
    res.status(404).send("Ruta no existente"); 
    });
The last line of code registers a catch-all route handler. This means that if a request is made to an endpoint that is not defined in the application, this route handler will be executed. This route handler simply sends a 404 error response indicating that the route does not exist.

**Summary**
This code initializes an Express application and registers the necessary middleware to handle incoming requests. It then starts the application and listens for incoming requests on the specified port. The application also imports and registers a set of route handlers to handle requests to different endpoints. Finally, the application registers a catch-all route handler to handle requests to endpoints that are not defined in the application.

## Database.js
The code is a Node.js script that connects to a MySQL database and validates the connection. It does this by using the following steps:

    const mysql =  require("mysql2");
    require("dotenv").config();

It requires the  `mysql2`  and  `dotenv`  modules.   
It uses the    `dotenv`  module to load the database connection credentials from the    `.env`  file.

    const  connection  = mysql.createPool({
        host: process.env.HOST_DATABASE,
        user: process.env.USER_DATABASE,
        database: process.env.NAME_DATABASE,
        });
It creates a MySQL connection pool using the  `mysql2`  module.

        const  validateConnection  = () => {
        connection.getConnection((errorConnection, connection) => {
    	    if (!errorConnection) {
    		    console.log("Sucefull connection with database");
    		    connection.release();
    	    } else {
    		    console.error(
    		    "Error to database connection: ",
    		    errorConnection.code,
    		    " \nReconnect...."
    		    );
    		    setTimeout(validateConnection, 5000);
    	    }
    	    });
       };
It defines a function called  `validateConnection()`  that does the following:
    It tries to get a connection from the pool.
    If the connection is successful, it logs a message to the console and releases the connection.
    If the connection is unsuccessful, it logs an error message to the console and retries after 5 seconds.
 

    validateConnection();
    module.exports  = {
	    connection,
    };
It calls the  `validateConnection()`  function.
It exports the  `connection`  object so that it can be used in other modules.

**Summary**
To summarize, the code does the following:
-   Connects to a MySQL database using a connection pool.
-   Validates the database connection.
-   Exports the database connection object so that it can be used in other modules.


## Models

### Query.js
This function takes two arguments: an SQL query and an optional data object. The function then uses the `connection` object from the `database` module to execute the query. If the query is successful, the function returns the results as an object. Otherwise, the function throws an error.

To use the `query()` function, you would first import the module into your code:

    const { query } = require("./query");
    
Then, you could call the `query()` function to execute an SQL query

    const results = await query("SELECT * FROM users WHERE name = ?", ["John Doe"]);
The `results` variable would then contain an object containing the results of the query.

**Summary**
-   Imports the  `connection`  object from the  `database`  module.
-   Exports a function called  `query()`  that takes two arguments: an SQL query and an optional data object.
-   Executes the SQL query using the  `connection`  object and returns the results as an object.
-   If the query fails, throws an error.

## Controllers
### QueriesControllers.js
The code first imports the `query` function from the `../../models/query` module and the `paramsValidation` function from the `./validation` module.

    const { query } =  require("../../models/query");
    const { paramsValidation } =  require("./validation");

The `queryGet` function takes two parameters: `request` and `response`. The `request` parameter contains information about the incoming HTTP request, such as the request path, query parameters, and request body. The `response` parameter is used to send a response back to the client.

The `queryGet` function first gets the `table` and `id` parameters from the request path. If an `id` parameter is provided, the function uses it to construct a SQL query to select the corresponding record from the specified table. Otherwise, the function constructs a SQL query to select all records from the specified table.

The `queryGet` function then executes the SQL query and sends the results back to the client in the response. If the query returns multiple records, the function includes a `count` property in the response to indicate the number of records returned.

    const  resultQuery  =  await  query(sql);
    if (resultQuery.length >  1) {
	    response.json({
	    info: { count: resultQuery.length },
	    data: resultQuery,
    });
    } else {
	    response.json({ data: resultQuery });
    }

The `queryCreateRegister`, `queryUpdateRegister`, and `queryDeleteRegister` functions work in a similar way to the `queryGet` function, except that they are used to create, update, and delete records, respectively.

These functions are used to create a REST API to perform CRUD operations on a database.

### Validation.js
The first line of code imports the `query` function from the `../../models/query` module. This function is used to execute SQL queries on the database.

The second line of code defines a function called `paramsValidation()`. This function takes three parameters:

-   `condition`: An object containing the conditions for the SQL query.
-   `table`: The name of the database table to query.
-   `values`: An object containing the values to be used in the SQL query.

The `paramsValidation()` function performs the following steps:

1.  Constructs a SQL query to select all rows from the specified table.
2.  Executes the SQL query using the  `query()`  function.
3.  Iterates over the results of the query.
4.  For each condition in the  `condition`  object, checks to see if there is a corresponding column in the query results. If there is, increments the  `validation`  variable.
5.  For each value in the  `values`  object, checks to see if there is a corresponding column in the query results. If there is, increments the  `validation`  variable.

If the `validation` variable is not equal to the number of conditions and values, then the function throws an error. This indicates that there is an invalid condition or value in the request.

**Summary**
The `paramsValidation()` function validates the parameters for a SQL query. It checks to make sure that all of the conditions and values are valid and that there are no duplicate conditions or values. If any of the validations fail, the function throws an error.

This is used to prevent users from submitting invalid SQL queries. This help to protect the database from attacks and ensure that the data is always consistent.

## Routes
### QueriesRoutes.js

    const router = require("express").Router();
This line imports the Express Router class and creates a new router object. Router objects are used to group routes together and define the middleware that should be applied to them.

    const { queryGet, queryCreateRegister, queryUpdateRegister, queryDeleteRegister, } = require("../controllers/queriesControllers/queriesControllers");

This line imports four functions from the `queriesControllers` module. These functions will be used to handle the different HTTP requests that are made to the router.

    router.get("/:table", queryGet); 
    router.get("/:table/:id", queryGet);
These two lines define two GET routes. The first route will handle requests to the `/table` endpoint, and the second route will handle requests to the `/table/:id` endpoint. The `queryGet` function will be used to handle both of these requests.

    router.post("/:table", queryCreateRegister);
This line defines a POST route to the `/table` endpoint. The `queryCreateRegister` function will be used to handle this request.

    router.put("/:table/:id", queryUpdateRegister);
This line defines a PUT route to the `/table/:id` endpoint. The `queryUpdateRegister` function will be used to handle this request.

    router.delete("/:table/:id", queryDeleteRegister);
This line defines a DELETE route to the `/table/:id` endpoint. The `queryDeleteRegister` function will be used to handle this request.

    router.all("*", (req, res) => { 
	    res.status(404).json({ Error: "Informacion inexistente o invalida" }); 
    });
This line defines a catch-all route that will handle any requests that do not match any of the other routes that have been defined. This route will respond with a 404 Not Found status code and a JSON object with the error message "Informacion inexistente o invalida".

    module.exports = router;

This line exports the router object so that it can be used by other modules in the application.

**Summary:**

This code defines a router that is used to handle different HTTP requests to a database. The router has four routes:

-   GET  `/table`: Retrieves all of the records in the  `table`  table.
-   GET  `/table/:id`: Retrieves the record with the specified ID from the  `table`  table.
-   POST  `/table`: Creates a new record in the  `table`  table.
-   PUT  `/table/:id`: Updates the record with the specified ID in the  `table`  table.
-   DELETE  `/table/:id`: Deletes the record with the specified ID from the  `table`  table.