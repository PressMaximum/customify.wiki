### Add your custom fields.
```php
function customify_customizer_config($configs)
{
    $config = array(

        array(
            // your field here
        )
        // More fields here
    );

    return array_merge($configs, $config);
}
add_filter('customify/customizer/config', 'customify_customizer_config');
```
You can see all fields [here](https://github.com/FameThemes/customify/wiki/Fields)
