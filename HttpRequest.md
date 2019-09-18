## Usage:
The `__init__` method takes two keyword arguments, the `request_stream` which is the iterable request bytes and a `settings` object that affects certain behavior and parameters of the parser as described in [Settings](https://github.com/wrvenkat/request_parser/wiki/HttpRequest). The `settings` is optional and if is `None`, the default `Settings` is used.
```python
http_request = HttpRequest(request_stream=req_stream, settings=None)
```

### Methods
  `parse()`         - parse the entire request.  
  `parse_header()`  - parse only the HTTP request header.  
  `parse_body()`    - parse only the HTTP request body.