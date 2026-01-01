## Auto-generated Example

```php
/**
 * Callback function for the 'pubsubhubbub_supported_comment_feed_types' filter.
 *
 * @param array $string_list 
 * @return array The filtered value.
 */
function my_pubsubhubbub_supported_comment_feed_types_callback( array $string_list ) {
    // Your code here.
    return $string_list;
}
add_filter( 'pubsubhubbub_supported_comment_feed_types', 'my_pubsubhubbub_supported_comment_feed_types_callback' );
```

## Parameters

- *`array`* `$string_list`

## Files

- [includes/functions.php:82](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/functions.php#L82)
```php
\apply_filters( 'pubsubhubbub_supported_comment_feed_types', array( 'atom', 'rss2' ) )
```



[← All Hooks](Hooks)
