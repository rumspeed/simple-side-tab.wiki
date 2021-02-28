## Filter Tab Text examples 

Plugin filter: `rum_sst_plugin_text_for_tab`

### Add a Font Awesome Icon to the front of the tab text

_NOTE: assuming Font Awesome is supported with your theme_

```php
// filter the tab output to add a FontAwesome icon before the tab text
add_filter( 'rum_sst_plugin_text_for_tab', 'rum_filter_simple_side_tab_text', 10 , 1 ); 
function rum_filter_simple_side_tab_text( $text ) {

    $text = '<i class="far fa-life-ring"></i> ' . $text;

    return $text;
}
```

