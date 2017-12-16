Fields may be linked/required/folded according to a/multiple parent value(s). This is accomplished by appending a required argument, similar to the following, on ant given field:

```php
'required' => array('layout','=','1')
```

* The first value of the array is the field `name` in which to link the field to.
* The second value is the operation to perform.
* The third value is the value to compare against.
* The fourth value is the device to compare against (optional).

It can also be used with multiple `parent` required values. If all of these conditions are not met, this field will not be visible and the output CSS will not be used. An example is as
follows:

```php
'required' => array( 
    array('layout','=','1'), 
    array('type','!=','product') 
)
```

### Possible Operations

Keys         | Comparison Operation
------------ | -------------
`===`          | $a === $ab
`>`           | $a > $b
`<`            | $a < $b
`!= `          | $a != $b
`empty`        | True whenever value is empty or not set or is false
`not_empty`    | True whenever value not empty
`= `           | $a == $ab



