<img src="https://ask.edvard.dev/banner.png" alt="Ask" height="15vh">

# Ask
A backend programming language. Ask makes it incredibly easy to create REST APIs. Ask directly transpiles to Flask so no new deployment procedures are needed. Ask focuses on clear readable code and reduces a lot of boilerplate code when working with e.g. databases and JWT authentication.

## Feature Highlights
- Built-in JWT (JSON web token) authentication.
- Simple database management.
- Syntax heavily inspired by Python.
- Transpiles to plain Flask with no extra modules, libraries, etc. needed.

# Getting Started
Ask's syntax is basically the same as Python, so all valid Python code is valid Ask code. Ask is a translation layer for Flask, and reduces a lot of boilerplate code and abstracts away things like: database management, authentication, etc.

## Running Ask
- Download the `aks.py` file. You can also download `ask-watcher.py` if you want to use live transpilation.
- Write your code in a `.ask` file
- Download `requirements.txt`, and install the requirements (`pip install -r requirements.txt`)
- Transpile your code to Flask (Python) with `python3 ask.py [your file].ask`
- (Optional) If you want to use the watcher: `python3 ask-watcher.py [your file].ask`, the watcher by default uses a 5 second time out between checking your file, you can change this with an optional argument: `python3 flask-watcher.py [your file].ask [number of seconds, ex. 3]`

# Routes
Ask apps are built up of *routes* or *endpoints* which act like methods that get executed on requests to said route. You define a new route like this:
`@[method]('[path]'):`

The *method* is an HTTP method (e.g. `get`, `post`, `delete`, `put`, etc..). The *path* can contain parameters.
### Example
```python
@post('/v1/product/<product_id>'):
```

# Request data
You can obtain the JSON body, form data, and query parameters/arguments of a request with various built-in dictionaries.
- _body -> JSON Body.
- _form -> Form data.
- _args -> Query params/args.
- _req -> All combined together.

### Example
```python
@post('/v1/product/<product_id>'):
    # Get the JSON body of the request
    products[id]['name'] = _body['name']

    # Form data
    products[id]['name'] = _form['name']

    # Query params/arguments
    products[id]['name'] = _args['name']

    # All request data sources combined together
    products[id]['name'] = _req['name']
```

# Response
Use the `respond()` function, or `respond` keyword (deprecated), to return data.
Use the `status()` function to return a message and a status code e.g. 400, 404, etc..

### Example
```python
@post('/v1/product/<product_id>):
    if id in products.keys():
        products[id]['name'] = _body['name']
        products[id]['price'] = _body['price']
        
        respond(products[id])
  
    status('Not found!', 404)
```

# Classes
The constructor method for a class or model can use the name `_init` instead of the Python built-in `__init__`. Using `_init` fits in better with the other built-in names in Ask like ex. `_body` and `_db`.

# Dictionaries
In Ask dictionaries can be created with a JavaScript-like syntax (you don't have to put quotes around keys):

Ask
```javascript
product = {
    id: 1,
    name: 'Product 1',
    price: 40.5
}
```

Python
```python
product = {
    'id': 1,
    'name': 'Product 1',
    'price': 40.5
}
```

# Useful Built-In Methods
Ask has a few built-in methods that make common tasks easier.

## quick_set()
The quick_set() method can update all values with corresponding keys in a dictionary from e.g. the body of a request.

### Example (Python):
In Python you would have to do this:

```python
user = {
    'name': 'Name',
    'email': 'name@example.com'
}

# Let's say that the request body looks like this:
body = {
    'name': 'New name',
    'email': 'new@example.com'
}

# Update user
for key in body.keys():
    if key in user.keys():
      user[key] = body[key]
```

### Example (Ask)
In Ask it's much easier using the quickSet() method:
```python
user = {
    name: 'Name',
    email: 'name@example.com
}

# Let's say that the request body looks like this:
body = {
    name: 'New name',
    email: 'new@example.com'
}

# Update user
user = quickSet(user, body)
```

## Deep()
Deep() is used for selecting a dictionary from a list of dictionaries by value in said dictionary. This can be useful when you need to pick out e.g. a product by id from a list of products represented by dictionaries.

### Example (Python)
```python
products = [
    {
      'id': 1,
      'title': 'Product 1'
    },
    {
      'id': 2,
      'title': 'Product 2'
    },
    {
      'id': 3,
      'title': 'Product 3'
    }
]

# Let's say that we need to get the product with the id of 2.
selection = {}

for product in products:
    if product['id'] == 2:
      selection = product
      break
```

### Example (Ask)
```python
products = [
    {
      id: 1,
      title: 'Product 1'
    },
    {
      id: 2,
      title: 'Product 2'
    },
    {
      id: 3,
      title: 'Product 3'
    }
]

# Let's say that we need to get the product with the id of 2.
selection = deep(products, {id: 2})
```

## Serialize()
Automatic serialization of database queries. Note! To be able to utilize `serialize()` your database models need to have their own serialization method called: `s()` (like in our examples).

### Example (Ask)
```python
db_class User:
    id = _db.col(_db.int, _db.pk)
    username = _db.col(_db.str(100))
    password = _db.col(_db.str(256))
    fname = _db.col(_db.str(100))
    sname = _db.col(_db.str(100))

    def _init(self, username, password, fname, sname):
    self.username = username
    self.password = _hash.hash(password)
    self.fname = fname
    self.sname = sname

    def s(self):
        return {
            username: self.username,
            name: self.fname + ' ' + self.sname
        }

@get('/users'):
    respond {users: serialize(User._db.all())}
```

# Databases
Using a database is easy to set up and easy to work with. Ask reduces a lot of the Boilerplate code needed when doing the same thing in Flask.

## Setup
You will need to set up database models/tables. A database model is declared with the `db_class` or `db_model` (db_class is deprecated) keyword followed by the name of the model.

The first part of the model is setting up what columns the model will use and what data type they are.

All types start with `_db.` and some of the data types also support max length rules described in the parentheses after the datatype.

**You can use the following data types:**

- int -> Integer (whole number, ex. 35).
- str -> String (A sequence of characters).
- float -> Floating point number (ex. 3.5).
- bool -> Boolean value (True or False).

**You can also specify other attributes:**

- pk -> Primary key.
- unique -> Unique.
- nullable -> Nullable. 

Here is an example of a *Product* model.
```python
db_model Product:
    id = _db.col(_db.int, _db.pk)
    name = _db.col(_db.str(100), _db.unique)
    description = _db.col(_db.str(200))
    price = _db.col(_db.float)
    qty = _db.col(_db.int)
    
    def _init(self, name, description, price, qty):
        self.name = name
        self.description = description
        self.price = price
        self.qty = qty
```

You might also need a *serialization method* in the model for getting all values of the table in the format of ex. a dictionary. A serialization method can look like this:

```python
# Serialization
def s(self):
    return {
        name: self.name,
        description: self.description,
        price: self.price,
        qty: self.qty
    }
```

## Working with a database
You can add to, select from, delete from, and save to the database.

## Adding
When adding you simply pass in a new instance of one of your database classes to this function: `_db.add([instance here])`

### Example (Route for creating a new product)
```python
@post('/product'):
    if not _body or 'name' not in _body or 'description' not in _body or 'price' not in _body or 'qty' not in _body:
        status('Missing params', 400)
    
    name = _body['name']
    description = _body['description']
    price = _body['price']
    qty = _body['qty']
 
    new_product = Product(name, description, price, qty)
    _db.add(new_product)

    respond(new_product.s())
```

## Selecting (all)
Querying all rows from a table. You do this with the `_db.all()` method.

### Example (getting all products)
```python
# Get all products
@get('/product'):
    all_products = Product._db.all()
    
    respond({products: serialize(all_products)})
```

## Selecting (specific)
You can also select specific rows from a table. You do this with the `_db.get([id])` method.

### Example (getting a product by id)
```python
# Get a product
@get('/product/<id>)'):
    product = Product._db.get(id)
    
    respond(product.s())
```

## Selecting and Filtering
You can select rows based on a set of requirements or filters.

### Example (selecting all products that cost 200)
```python
@get('/product/<id>'):
    products = Product._db.get_by(price=200)
    
    respond({products: serialize(products)})
```

## Saving
When you've updated a row in your model you need to save/commit those changes. You do this with the `_db.save()` method.
You delete with the `_db.delete()` method

### Example (updating a product)
```python
# Update a product
@put('/product/<id>)'):
    product = Product._db.get(id)
    product.name = _body['name']
    product.description = _body['description']
    product.price= _body['price']
    product.qty = _body['qty']
 
    _db.save()

    respond(product.s())
```

### Example (deleting a product)
```python
# Delete a product
@delete('/product/<id>)'):
    product = Product._db.get(id)
    _db.delete(product)
    
    respond(product.s())
```

## Checking if a row exists in a table
You can check whether or not a row exists in a database table with the `exists()` function. It returns a boolean (True/False) and takes a database query as a parameter.

### Example (checking if a username is available)
```python
db_class User:
    id = _db.col(_db.int, _db.pk)
    username = _db.col(_db.str(100), _db.unique)
    password = _db.col(_db.str(256))

    def _init(self, username, password):
        self.username = username
        self.password = _hash.hash(password)

@post('/user/signup'):
    if not _body['username'] or not _body['password']:
        status('A username and a password is required', 400)

    # Check if user exists
    tmp_user = User._db.get_by(username=_body['username'])
    if _db.exists(tmp_user):
        status('Username taken', 400)

    new_user = User(_body['username'], _body['password'])
    _db.add(new_user)

    respond(new_user.s())
```

# JWT/Login
Ask has a built-in system for JWT (JSON web token) authentication.

## Setup
No boilerplate setup code is needed for configuring a JWT login system.

## Logging in
You use the `login()` function on the built-in `_auth` object to generate a token.

`_auth.login([USERNAME], [EXPIRY SECONDS])`

## Example of a login route
**NOTE!** *This is a demonstration example, you should use a database for a real-world login system!*

```python
@post('/login'):
    if _body['username'] and _body['password'] == 'password':
        _auth.login(_body['username'], 3600)

        respond {token: _auth.get_token()}
    else:
        respond 'Unable to verify'
```

## Protecting routes
You can protect any route and require a valid token when accessing that route with the `protected` decorator.

### Example:
```python
&protected
@get('/auth'):
    respond 'This is only viewable with a token'
```

This route will return *This is only viewable with a token* if the user provides a valid token. Otherwise, the route will. return either *Missing token!* or *Invalid token!* (400/401 responses).

# _auth properties
You can use the following properties from the `_auth` object:
- secret_key: Specify the secret key used for encoding/decoding tokens.
- login() : Method for generating a JWT.
- decode() : Return the payload for the current token.
- encode() : This is basically the same method as `login()` but with encode you provide the payload to be encoded, while `login()` takes a username and automatically converts it to a payload dictionary with an expiration value. Use `encode()` if you want to encode more data than just a username and an expiration. NOTE! When using `encode()` you have to create at least a key called **exp** that holds the current timestamp (unix epoch seconds) as it's value.
- is_valid() : Returns True if the current token is still valid.
- get_token() : Returns the token as a string.
- user() : Returns the user/username/email of the current authenticated user's token, you can also access this via the decode method: `_auth.decode()['user']`.

# Environment variables
Use the built-in object `_env` to work with environment variables.

## _Env Methods

### Get()
Returns the value of an environment variable
*Usage*
`_env.get([KEY/ENV NAME])`


# Hashing
Ask has a built-in set of methods for hashing using the sha256 algorithm. These methods can be call using the built in '_hash' object.

## _Hash Methods

### Hash()
Takes in a value and returns that value hashed with sha256.
*Usage*
`_hash.hash([VALUE])`

### Check()
Takes in a hashed value and a non-hashed value and returns True if they match.
*Usage*
`_hash.check([SHA56 HASH], [VALUE])`

# Prevent Attacks with Limiting
You can secure your routes by setting up a limiter rule. These rules can ex. only allow a request (from the same IP) every 5 seconds. Rules are described in "natural language", ex. `5 per minute` or `100/day`, etc..
You can set up limiting for any route using the `limit` decorator.

### Example
```python
&limit('100 per hour')
@get('/example'):
    respond 'Hello, World!'
```

# Askfile & Configuring the Transpiler

You can configure and change default settings for the transpiler by creating a file called *Askfile* in your project's root directory. It's a JSON file built up of *sections* that contain *properties*.

### Example of an Askfile
```json
{
  "[section name]": {
    "[property here]": "[value]",
    ...
  },
  ...
}
```

## Available configurations
**More coming soon**

### Database

- Section name in the *Askfile*: `db`.

**Path**

- Property name in the *Askfile*: `path`.

You can change the location and file name of the automatically generated sqlite database file. The default location is the project root with the file name: *db.db*. 

**Example**
```json
{
  "db": {
    "path": "my_folder/database.db"
  }
}
```

# Help & Feedback
I am happy to help if you have any problems or questions. Please also message me if you find any bugs/problems in Ask and/or in this documentation.

[GitHub](https.//github.com/Buscedv)

[Email](mailto:me@edvard.dev)
