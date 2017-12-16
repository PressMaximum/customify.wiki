### Common Parameters
* `name`: Field name.
* `type`: Field Type.
* `device_settings`: Optional. Show settings for each devices.
* `default`: Optional. Default value.
* `priority`: Optional. Field priority.
* `theme_supports`: Optional. This can be used to hide a setting if the theme lacks support for a specific feature (using add_theme_support). [More Details](https://codex.wordpress.org/Class_Reference/WP_Customize_Manager/add_setting)
* `section`: Customize section, Any readily available or user defined section. [More details](https://codex.wordpress.org/Class_Reference/WP_Customize_Manager/add_control) 
* `title`: Title of field.
* `description`: Description of field.
* `selector`: Optional. CSS Selector, use for selective refresh.
* `css_format`: Optional. Use for style live view.
* `render_callback`: Optional. Function/Class name to render content.
* `required`: Optional. Fields may be linked/required/folded according to a/multiple parent value(s).
* `transport`: Optional. This can be either 'refresh' (default) or 'postMessage'. Only set this to 'postMessage' if you are writing custom Javascript to control the Theme Customizer's live preview.

### Text

```php
array(
    'name' => 'text',
    'type' => 'text',
    'transport' => 'postMessage', // or refresh
    'section' => 'customify_section',
    'title' => __('Text Field', 'customify'),
    'description' => __('This is description', 'customify'),
)
```

### TextArea

```php
array(
    'name' => 'text',
    'type' => 'textarea',
    'transport' => 'postMessage', // or refresh
    'section' => 'customify_section',
    'title' => __('TextArea Field', 'customify'),
    'description' => __('This is description', 'customify'),
)
```
### Checkbox

```php
array(
    'name' => 'checkbox',
    'type' => 'checkbox',
    'label' => __('Checkbox', 'customify'),
    'section' => 'customify_section',
    'description' => __('This is description', 'customify'),
    'setting_type' => 'checkbox',
    'checkbox_label' => __('This is checkbox label', 'customify'),
),
```
### Radio

```php
array(
    'name' => 'radio',
    'type' => 'radio',
    'default' => '2',
    'section' => 'customify_section',
    'title' => __('Radio', 'customify'),
    'description' => __('This is description', 'customify'),
    'choices' => array(
        '1' => __('One', 'customify'),
        '2' => __('Two', 'customify'),
        '3' => __('Three', 'customify'),
    )
)
```

```php
array(
    'name' => 'radio',
    'type' => 'radio',
    'default' => '2',
    'section' => 'customify_section',
    'title' => __('Radio', 'customify'),
    'description' => __('This is description', 'customify'),
    'choices' => array(
        '1' => __('One', 'customify'),
        '2' => __('Two', 'customify'),
        '3' => __('Three', 'customify'),
    )
)
```

### Radio Group

```php
array(
    'name' => 'radio_group',
    'type' => 'radio_group',
    'default' => '2',
    'section' => 'customify_section',
    'title' => __('Radio Group', 'customify'),
    'description' => __('This is description', 'customify'),
    'choices' => array(
        '1' => __('One', 'customify'),
        '2' => __('Two', 'customify'),
        '3' => __('Three', 'customify'),
        '4' => __('4', 'customify'),
        '5' => __('Five', 'customify'),
    )
)
```

### Image Select

```php
array(
    'name' => 'image_select',
    'type' => 'image_select',
    'device_settings' => true,
    'default' => '3',
    'section' => 'customify_section',
    'title' => __('Image Select', 'customify'),
    'description' => __('This is description', 'customify'),
    'choices' => array(
        '1' => array(
            'img' => 'https://cdn4.iconfinder.com/data/icons/unigrid-layout/60/021_layout_wireframe_grid_chat_messages_conversation_forum-128.png',
            //'label' => 'Option_1'
        ),
        '2' => array(
            'img' => 'https://cdn4.iconfinder.com/data/icons/unigrid-layout/60/021_layout_wireframe_grid_posts_list-128.png',
            //'label' => 'Option_2'
        ),
        '3' => array(
            'img' => 'https://cdn4.iconfinder.com/data/icons/unigrid-layout/60/021_layout_wireframe_grid_list_checkboxes-128.png',
            //'label' => 'Option_3'
        ),
        '4' => array(
            'img' => 'https://cdn4.iconfinder.com/data/icons/unigrid-layout/60/021_layout_wireframe_grid_wizard_step_steps-128.png',
            //'label' => 'Option_4'
        ),
    )
)
```


### Color Picker

```php
array(
    'name' => 'color',
    'type' => 'color',
    'default' => '#f5f5f5',
    'transport' => 'postMessage', // or refresh
    'section' => 'customify_section',
    'title' => __('Color', 'customify'),
    'description' => __('This is description', 'customify'),
    'selector' => 'h4',
    'css_format' => 'color: {{value}}'
)
```

### Text Align

```php
array(
    'name' => 'text_align',
    'type' => 'text_align',
    'default' => 'left', // Can be left, right, center, justify
    'transport' => 'postMessage', // or refresh
    'section' => 'customify_section',
    'title' => __('Text Align', 'customify'),
),
```

### Text Align No Justify 

```php
array(
    'name' => 'text_align',
    'type' => 'text_align_no_justify',
    'default' => 'left', // Can be left, right, center, justify
    'transport' => 'postMessage', // or refresh
    'section' => 'customify_section',
    'title' => __('Text Align', 'customify'),
),
```


### CSS Ruler
```php
array(
    'name' => 'css_ruler',
    'device_settings' => true,
    'type' => 'css_ruler',
    'default' => null,
    'transport' => 'postMessage', // or refresh
    'section' => 'customify_section',
    'theme_supports' => '',
    'title' => __('CSS Ruler', 'customify'),
    'description' => __('This is description', 'customify'),
    'selector' => 'h4',
    'css_format' => array(
        'top' => 'padding-top: {{value}}',
        'right' => 'padding-right: {{value}}',
        'bottom' => 'padding-bottom: {{value}}',
        'left' => 'padding-left: {{value}}',
    )
)
```

### Icon Picker

```php
array(
    'name' => 'icon',
    'type' => 'icon',
    'device_settings' => false,
    'default' => '',
    'section' => 'customify_section',
    'title' => __('Icon', 'customify'),
    'description' => __('This is description', 'customify'),
)
```


### Slider

```php
array(
    'name' => 'slider',
    'type' => 'slider',
    'device_settings' => false,
    'default' => 20,
    'min' => -1,
    'max' => 10,
    'step' => .1,
    'section' => 'customify_section',
    //'priority' => 22,
    'theme_supports' => '',
    'title'          => __( 'Slider', 'customify' ),
    'description' => __( 'This is description',  'customify' ),
    'selector' => 'h4',
    'css_format' => 'font-size: {{value}}'
)
```

### Group

```php
array(
    'name' => 'group',
    'type' => 'group',
    'section' => 'customify_section',
    'title' => __('Group', 'customify'),
    'description' => __('This is description', 'customify'),
    'live_title_field' => 'title',
    'default' => array(
        'title' => __('Title 1', 'customify'),
        'content' => __('Content 1', 'customify'),
    ),
    'fields' => array(
        array(
            'name' => 'title',
            'type' => 'text',
            'device_settings' => true,
            'label' => __('Title', 'customify'),
        ),
        array(
            'name' => 'image',
            'type' => 'image',
            'label' => __('Image', 'customify'),
        ),
        array(
            'name' => 'select',
            'type' => 'select',
            'label' => __('Select', 'customify'),
            'description' => __('Select 2 to show text area', 'customify'),
            'choices' => array(
                1 => 1,
                2 => 2,
                3 => 3
            )
        ),
        array(
            'name' => 'content',
            'type' => 'textarea',
            'label' => __('Textarea', 'customify'),
            'required' => array('select', '==', '2')
        ),
    )
)

```

### Repeater

```php
array(
    'name' => 'repeater',
    'type' => 'repeater',
    'section' => 'customify_section',
    'title' => __('Repeater', 'customify'),
    'description' => __('This is description', 'customify'),
    'live_title_field' => 'title',
    'limit' => 4,
    'limit_msg' => __('Just limit 4 item, Ability HTML here', 'customify'),
    'default' => array(
        array(
            'title' => __('Title 1', 'customify'),
            'content' => __('Content 1', 'customify'),
        ),
        array(
            'title' => __('Title 2', 'customify'),
            'content' => __('Content 2', 'customify'),
        )
    ),
    'fields' => array(
        array(
            'name' => 'title',
            'type' => 'text',
            'label' => __('Title', 'customify'),
        ),
        array(
            'name' => 'slider',
            'type' => 'slider',
            'device_settings' => true,
            'label' => __('Slider', 'customify'),
        ),
        array(
            'name' => 'image',
            'type' => 'image',
            'label' => __('Image', 'customify'),
        ),
        array(
            'name' => 'select',
            'type' => 'select',
            'label' => __('Select', 'customify'),
            'description' => __('Select 2 to show text area', 'customify'),
            'choices' => array(
                1 => 1,
                2 => 2,
                3 => 3
            )
        ),
        array(
            'name' => 'content',
            'type' => 'textarea',
            'label' => __('Textarea', 'customify'),
            'required' => array('select', '==', '2')
        ),
    )
)
```

