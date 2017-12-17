### General Fields

By default all field can use `css_format` as a string: 
```php
'css_format' => 'font-size: {{value}}'
```

If `device_settings` is `true` `css_format` will be an array:
```php
'css_format' => array(
    'desktop' => 'font-size: {{value}}',
    'tablet' => 'font-size: {{value}}',
    'mobile' => 'font-size: {{value}}',
)
```
The key is device name.

### CSS Ruler

```php
'css_format' => array(
    'top' => 'padding-top: {{value}}',
    'right' => 'padding-right: {{value}}',
    'bottom' => 'padding-bottom: {{value}}',
    'left' => 'padding-left: {{value}}',
)
```

If `device_settings` is `true` `css_format` will still look like a above no need key settings for each device.

### Typography
Just use `'css_format' => 'typography',` for this field.

### Background 
Just use `'css_format' => 'background',` for this field.




