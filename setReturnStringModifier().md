*v1.0.0*

```php
$Router->setReturnStringModifier($pre, $post);
```

# Inputs

`$pre` *optional*
* `null` or string, a string to add to the beggining of the returned string from [process()](process())

`$post` *optional*
* `null` or string, a string to add to the end of the returned string from [process()](process())



# Description

Modify the string that is returned by [process()](process()).


# Returns

null


# Exceptions

none


# Notes

Class default is no modification to returned string i.e. `null`, `null`.
