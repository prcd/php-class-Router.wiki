*v1.0.0*

```php
$Router->getRequest($index);
```

# Inputs

`$index` *optional*
* A specific part of the request to return.


# Description

The request string is exploded into an array using `/`s as delimiters. The entire array will be returned or a specific value matching the submitted `$index`.


# Returns

An array of the request or a string of a specific part.


# Exceptions

If the submitted `$index` does not exist.
