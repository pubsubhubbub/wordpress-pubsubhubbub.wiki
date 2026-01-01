## Auto-generated Example

```php
/**
 * Callback function for the 'pubsubhubbub_show_discovery' filter.
 *
 * @param mixed $show_discovery 
 * @return mixed The filtered value.
 */
function my_pubsubhubbub_show_discovery_callback( $show_discovery ) {
    // Your code here.
    return $show_discovery;
}
add_filter( 'pubsubhubbub_show_discovery', 'my_pubsubhubbub_show_discovery_callback' );
```

## Parameters

- `$show_discovery`

## Files

- [includes/functions.php:51](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/functions.php#L51)
```php
\apply_filters( 'pubsubhubbub_show_discovery', $show_discovery )
```



[← All Hooks](Hooks)
