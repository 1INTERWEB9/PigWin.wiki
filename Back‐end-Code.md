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