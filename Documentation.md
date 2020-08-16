<img src="https://ask.edvard.dev/banner.png" alt="Ask" height="5vh">

Ask
A backend programming language. Ask makes it incredibly easy to create REST apis. Ask directly transpiles to Flask so no new deployment procedures. Ask focuses on clear readable code and reduces a lot of boilerplate code when working with ex. databases.

# Getting Started
Ask's syntax is basically the same as Python, so all valid Python code is valid Ask code. Ask is a translation layer for Flask, and reduces a lot of boilerplate code.

## Running Ask
- Download the `aks.py` file. You can also download `ask-watcher.py` if you want to use live transpilation.
- Write your code in a `.ask` file
- Download `requirements.txt`, and install the requirements (`pip3 install -r requirements.txt`)
- Transpile your code to Flask (Python) with `python3 ask.py [your file].ask`
- (Optional) If you want to use the watcher: `python3 ask-watcher.py [your file].ask`, the watcher by default uses a 5 second time out between checking your file, you can change this with an optional argument: `python3 flask-watcher.py [your file].ask [number of seconds, ex. 3]`

# Routes
Scripts is built up of *routes* or *endpoints* which act like methods that get executed on requests to said route. You define a new route like this:
`@[method]('[path]'):`

The *method* can be any HTTP method (ie. `get`, `post`, `delete`, `put`, etc..). The *path* can contain parameters.
### Example
```python
@post('/v1/product/<product_id>):
```

# Request body
You can obtain the JSON body of a request with the built-in `_body` variable.
### Example
```python
@post('/v1/product/<product_id>):
  products[id]['name'] = _body['name']
  products[id]['price'] = _body['price']
```

# Response
You can return a response from a route with the `respond()` method, which also converts the data to JSON. You can also return a status with the `status()` method.
### Example
```python
@post('/v1/product/<product_id>):
  if id in products.keys():
    products[id]['name'] = _body['name']
    products[id]['price'] = _body['price']
  
    respond(products[id])
  
  status(404)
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
```javascript
product = {
  'id': 1,
  'name': 'Product 1',
  'price': 40.5
}
```

# Useful Built-In Methods
Ask has a few built-in methods that make ex. updating dictionaries on ex. a PUT request easier.

## quickSet()
The quickSet() method can update all values with corresponding keys in a dictionary from ex. the body of a request.

### Example (Python):
In Python you would have to do this:

```python
user = {
  'name': 'Name',
  'email: 'name@example.com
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
Deep() is used for selecting a dictionary from a list of dictionaries by value in said dictionary. This can be useful when you need to pick out ex. a product by id from a list of products represented by dictionaries.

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

# Databases
Using a database is easy to set up and easy to work with in Ask. Ask reduces a lot of the Boilerplate code needed when doing the same thing i Flask.

## Setup
You will need to set up database models for your "tables". A database model is declared with the `model` keyword followed by the name of the model.

The first part of the model is setting up what columns the model will use and what data type they are.

All types start with `_db.` and some of the data types also support max length rules described in the parentheses after the datatype.

**You can use the following data types:**

- int -> Integer (whole number, ex. 35).
- str -> String (A sequence of characters).
- float -> Floating point number (ex. 3.5).

**You can also specify other attributes:**

- pk -> Primary key.
- unique -> Unique.
- nullable -> Nullable. 

Here is an example of a *Product* model.
```python
model Product:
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
    status(400)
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
  response = []
  
  for product in all_products:
    response.append(product.s())
  
  respond(response)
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
  
  result = []
  
  for product in products:
    result.append(product.s())
  
  respond(result)
```

## Saving
When you've deleted or updated a row in your model you need to save/commit those changes. You do this with the `_db.save()` method.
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

## The final script (for reference)
```python
# Initialize database
_db.init()

# Product class/model
db_class Product:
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

  # Serialization
  def s(self):
    return {
      name: self.name,
      description: self.description,
      price: self.price,
      qty: self.qty
    }

# Create a product
@post('/product'):
  if not _body or 'name' not in _body or 'description' not in _body or 'price' not in _body or 'qty' not in _body:
    status(400)
  name = _body['name']
  description = _body['description']
  price = _body['price']
  qty = _body['qty']

  new_product = Product(name, description, price, qty)

  _db.add(new_product)

  respond(new_product.s())

# Get all products
@get('/product'):
  all_products = Product._db.all()
  response = []

  for product in all_products:
    response.append(product.s())
  
  respond(response)

# Get a product
@get('/product/<id>)'):
  product = Product._db.get(id)
  respond(product.s())

# Update a product
@put('/product/<id>)'):
  product = Product._db.get(id)

  product.name = _body['name']
  product.description = _body['description']
  product.price= _body['price']
  product.qty = _body['qty']

  _db.save()

  respond(product.s())

# Delete a product
@delete('/product/<id>)'):
  product = Product._db.get(id)
  _db.delete(product)

  respond(product.s())

```

# JWT/Login
Ask has a built-in system for JWT (JSON web token) authentication.

## Setup
No boilerplate setup code is needed for configuring a JWT loging system. Yuu only need to tell Ask what secret key you are using.
Put this somewhere at the top of your file:

`_auth.secret_key = [YOUR SECRET KEY]`

## Logging in
You use the `login()` function on the built-in `_auth` object to generate a token.

`_auth.login([USERNAME], [EXPIRY SECONDS])`

## Example of a login route
**NOTE!** *This is a demonstration example, you should use a database for a real-world login system!*

```python
@post('/login'):
  if _body['username'] and _body['password'] == 'password':
    _auth.login(_body['username'], 30)

    respond({token: _auth.token.decode('utf-8')})
  else:
    respond('Unable to verify')
```

## Protecting routes
You can protect any route and require a valid token when accessing that route with the `protected` decorator.

### Example:
```python
&protected
@get('/auth'):
	respond('This is only viewable with a token')
```

This route will return *This is only viewable with a token* if the user provides a valid token. Otherwise the route will. return either *Missing token!* or *Invalid token!* (both 403 responses).

# _auth properties
You can use the following properties from the `_auth` object:
- secret_key : The secret key used for encoding/decoding tokens.
- token : The current token
- login() : Method for generating a JWT.
- decode() : Return the payload for the current token.
- encode() : This is basically the same method as `login()` but with encode you provide the payload to be encoded, while `login()` takes a username and automatically converts it to a payload dictionary with an expiration value. Use `encode()` if you want to encode more data than just a username and an expiration. NOTE! When using `encode()` you have to create at least a key called **exp** that holds the current unix epoch seconds as it's value.
- is_valid() : Returns True if the current token is still valid.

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
    respond('Hello, World!')
```

# Other Useful Methods

## Halt()
Halt stops the rest of the script and responds with a message and a status code.
*Usage**
halt([MESSAGE], [STATUS CODE])