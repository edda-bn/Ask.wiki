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


