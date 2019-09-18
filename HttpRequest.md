## Usage:
The `__init__` method takes two keyword arguments, the `request_stream` which is the iterable request bytes and a `settings` object that affects certain behavior and parameters of the parser as described in [Settings](https://github.com/wrvenkat/request_parser/wiki/Settings). The `settings` is optional and if is `None`, the default `Settings` is used.
```python
http_request = HttpRequest(request_stream=req_stream, settings=None)
```

## Methods
### Parsing methods
|     |             |
| -------------        |-------------
|`parse()`             | parse the entire request
|`parse_header()`      | parse only the HTTP request header
|`parse_body()`        | parse only the HTTP request body

### Accessing HTTP Information
| Attributes      |             |
| -------------         |-------------
|`GET`                  | holds the URL query string in a dictionary of the format `key: [value1, value2]`
|`POST`                 | holds the POST parameters in a form data and multipart request in a dictionary of the format `key: [value1, value2]`<br><br>For a `multipart/form-data` request, the `POST` attribute takes the form,<br> `param_name: [{'data' : value, key1: value1, key2: value2}]`&nbsp; where the mapping `'data': value` holds the `value` of `param_name`.
|`FILES`       | holds the uploaded files in a `multipart/form-data` request in a dictionary of the format `name: <UploadedFileObject>`&nbsp; where `name` is the value of the `name` attribute in the request
|`META`       | holds the raw information about a request obtained from the request header in a dictionary. For example, the dictionary of request headers can be accessed by `http_request.META[MetaDict.Info.REQ_HEADERS]`&nbsp; where [`MetaDict`](https://github.com/wrvenkat/request_parser/blob/master/request_parser/http/constants.py) is a class which holds the keys to the `META` dictionary.<br><br>Accessing the HTTP request headers would be the most frequent and expected usage for the `META` attribute.  For a sample of the information contained in this attribute, please image below.<br>![alt text](https://github.com/wrvenkat/request_parser/blob/master/.md/imgs/meta_dict.png)
|         |
