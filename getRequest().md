*v1.0.0*  
*v1.2.0*

```php
$Router->getRequest($index, $strict);
```

# Inputs

`$index` *optional*
* A specific part of the request to return.

`$strict` *optional*
* Boolean, (default is `true`)if `true` will throw an Exception if index does not exist.


# Description

The request string is exploded into an array using `/`s as delimiters. The entire array will be returned or a specific value matching the submitted `$index`.


# Returns

An array of the request, a string of a specific part or false if index does not exist and strict mode is off.


# Exceptions

If strict mode is on, throws if the submitted `$index` does not exist.

# Notes

Strict mode option added in v1.2.0
