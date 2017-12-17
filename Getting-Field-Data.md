### Get setting data

```php
$data = Customify_Customizer()->get_setting( $field_name );
```
This method will return default data in your config field if data is null.

### Get setting data use `get_theme_mod`
Also, you can use `get_theme_mod` to get saved data.

```php
get_theme_mod( $name, $default );
```
See [more details](https://codex.wordpress.org/Function_Reference/get_theme_mod) 

