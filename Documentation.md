![Ask](https://raw.githubusercontent.com/Buscedv/Ask/master/cover.png "Ask")
# Getting Started
Ask's syntax is basically the same as Python, so all valid Python code is valid Ask code. Ask is a translation layer for Flask, and reduces a lot of boilerplate code.

A bg difference between Python and Ask is that variables in Ask are written with a `$` before.

# Routes
Scripts is built up of *routes* or *enpoints* which act like methods that get executed on requests to said route. You define a new route like this:
`@[method]('[path]'):`

The *method* can be any http method (ie. `get`, `post`, `delete`, `put`, etc..). The *path* can contain parameters.
### Example
```python
@post('/v1/product/$product_id):
```

# Request body
You can obtain the JSON body of a request with the built-in `_body` variable.
### Example
```python
@post('/v1/product/$product_id):
  $products[$id]['name'] = $_body['name']
  $products[$id]['price'] = $_body['price']
```

# Response
You can return a response from a route with the `respond()` method, which also converts the data to JSON. You can also return a status with the `status()` method.
### Example
```python
@post('/v1/product/$product_id):
  if $id in $products.keys():
    $products[$id]['name'] = $_body['name']
    $products[$id]['price'] = $_body['price']
  
    respond($products[$id])
  
  status(404)
```

# Classes
The constructor method for a class can use the name `_init` instead of the Python built-in `__init__`. Using `_init` fits in better with the other built-in names in Ask like ex. `$_body` and `$_db`.

# Dictionaries
In Ask dictionaries can be created with a JavaScript-like syntax (you don't have to put quotes around keys):

Ask
```javascript
$product = {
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
Ask has a few built-in methods that make ex. updating dictionaries on a put request easier.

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
$user = {
  name: 'Name',
  email: 'name@example.com
}

# Let's say that the request body looks like this:
$body = {
  name: 'New name',
  email: 'new@example.com'
}

# Update user
$user = quickSet($user, $body)
```

## Deep()
Dep() is used for selecting a dictionary from a list of dictionaries by value in the said dictionary. This can be useful when you need to pick out ex. a product by an id from a list of products represented by dictionaries.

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
$products = [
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
$selection = deep($products, {id: 2})
```




