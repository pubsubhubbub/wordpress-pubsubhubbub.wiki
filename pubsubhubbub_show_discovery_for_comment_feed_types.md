## Auto-generated Example

```php
/**
 * Callback function for the 'pubsubhubbub_show_discovery_for_comment_feed_types' filter.
 *
 * @param mixed $supported_comment_feed_types 
 * @return mixed The filtered value.
 */
function my_pubsubhubbub_show_discovery_for_comment_feed_types_callback( $supported_comment_feed_types ) {
    // Your code here.
    return $supported_comment_feed_types;
}
add_filter( 'pubsubhubbub_show_discovery_for_comment_feed_types', 'my_pubsubhubbub_show_discovery_for_comment_feed_types_callback' );
```

## Parameters

- `$supported_comment_feed_types`

## Files

- [includes/functions.php:41](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/functions.php#L41)
```php
\apply_filters( 'pubsubhubbub_show_discovery_for_comment_feed_types', get_supported_comment_feed_types() )
```



[← All Hooks](Hooks)
