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

Current support field types (v0.2.2):
* `text`
* `textarea`
* `select`
* `checkbox`
* `multiple_checkbox`
* `image`
* `html`
