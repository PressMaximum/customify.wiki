Code:
```php
add_action( 'customify/metabox/init','customify_your_custom_metabox_fields');

function customify_your_custom_metabox_fields( $metabox ){

   $metabox->field_builder->add_tab( 'custom_tab', array(
	'title' => __( 'Custom Tab', 'customify-pro' ),
	'icon' => 'dashicons dashicons-admin-page'
   ) );

    $metabox->field_builder->add_field( array(
	'title' => __( 'Custom field', 'customify-pro' ),
	'type'  => 'text',
	'tab'   => 'custom_tab',
	'name'  => 'page_header_title'
   ) );
}

```

Add field args:
```php
$args = array(
	'title' => '', // Field Type
	'label' => '', // Alias of title
	'type' => 'text', // Field type
	'tab' => 'text', // Tab id
	'name' => '', // Input name
	'description' => '', // Field description
	'desc' => '', // Alias of description
	'content' => '', // For html content
	'default' => null, // Default value
	'show_default' => false, // Show default for select type only
	'default_label' => false, // Show default label for select type only
	'placeholder' => '', // Input Place holder for text , textarea
	'choices' => array(), // For field type multiple_checkbox and select\\\\
	'options' => array() // Alias of choices
);
```

Current support field types (v0.2.2):
* `text`
* `textarea`
* `select`
* `checkbox`
* `multiple_checkbox`
* `image`
* `html`
