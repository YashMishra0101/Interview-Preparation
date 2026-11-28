### Important terms and their purposes

1\. HTTP (Hypertext Transfer Protocol)

- A communication protocol used to transfer data between a client (frontend) and a server (backend).
- It can transfer different types of data, including JSON, text, images, videos, and files.

2\. JSON (JavaScript Object Notation)

- A lightweight, text-based format used to represent and exchange structured data between applications.
- It organizes data using key-value pairs and supports objects, arrays, strings, numbers, booleans, and null.

3\. `JSON.stringify()`

- Converts a JavaScript value (such as an object or array) into a JSON-formatted string.
- Used when sending JavaScript data through an HTTP request body as JSON.

4\. `Content-Type`

- An HTTP header that tells the receiver what format the request or response body contains.
- For example, `application/json` indicates JSON data, while `image/png` indicates a PNG image.

5\. `express.json()`

express.json is a built-in middleware that takes the JSON text from the request body and converts it into a JavaScript object. It makes that object available on req.body, so we can use it in our routes.

With app.use(express.json()), every incoming request that has JSON data gets converted automatically into a JavaScript object, and you can read it from req.body in any route.

6\. `res.json()`

res.json() is the opposite side of express.json(), Yash. It’s a method on the response object that sends data back to the client as JSON.
It converts a JavaScript object into JSON, sets the Content-Type header to application/json, and sends it to the client as the response.

7. app.use
   app.use is the method Express gives you to register middleware. You pass it a middleware function, and Express runs that function on incoming requests, in the order you registered it.
   If you don’t give a path, like app.use(express.json()), it runs for every request. If you give a path, like app.use('/api', myMiddleware), it runs only for requests that start with /api.

- Without a path: `app.use(express.json())` makes the middleware global, so it runs for every request.
- With a path: `app.use('/api', myMiddleware)` makes it path-specific, so it runs only for requests whose URL starts with `/api`.

----------------------------------

1.Primary key: A primary key uniquely identifies each row in its own table, and it can never be empty or duplicated. Each table normally has just one, like the id column in a users table.

2.Foreign key: A foreign key is a column in one table that points to the primary key of another table, which links the two tables together.

3.Constraint: A constraint is a rule on a table's columns that the database itself enforces, so invalid data can't get in. If an insert or update breaks the rule, Postgres rejects it with an error.

The common ones are NOT NULL, which means a column can’t be empty, UNIQUE, which means no duplicate values, PRIMARY KEY, FOREIGN KEY, and CHECK, which lets you write your own condition like price must be above zero. 

Common constraints:

NOT NULL: the column can’t be empty
UNIQUE: no duplicate values
PRIMARY KEY: unique and not null, identifies the row
FOREIGN KEY: value must exist in the referenced table
CHECK: your own condition, like price must be above zero

In Prisma

@id creates the primary key
@relation creates the foreign key
@unique creates a UNIQUE constraint
A field without ? becomes NOT NULL by default


------------------------------------------------

