## Filter tab display value examples

Plugin filter: `rum_sst_plugin_display_tab`

### Conditionally turn off the tab on the homepage

```php
// filter the display_tab value to conditionally turn off the tab on the homepage
add_filter( 'rum_sst_plugin_display_tab', 'rum_filter_simple_side_tab_display', 10 , 1 );
function rum_filter_simple_side_tab_display( $display ) {

    if ( is_front_page() ) {
        $display = false;
    }

    return $display;
}
```

### Turn tab off on multiple pages

```php
// filter the display_tab value to conditionally turn off the tab on multiple pages
add_filter( 'rum_sst_plugin_display_tab', 'rum_filter_simple_side_tab_display', 10 , 1 );
function rum_filter_simple_side_tab_display( $display ) {
 
    // returns false when the Pages displayed is either post ID = 42, or post_name is "about-me", or post_title is "About Me And Joe".
    if ( is_page( array( 42, 'about-me', 'About Me And Joe' ) ) ) {
        $display = false;
    }

    return $display;
}
```
