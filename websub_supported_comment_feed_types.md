
Filter the list of supported comment feed types for WebSub.

## Auto-generated Example

```php
/**
 * Filter the list of supported comment feed types for WebSub.
 *
 * @param mixed $feed_types_list_of_supported_comment_feed_types_default 
 * @return mixed The filtered value.
 */
function my_websub_supported_comment_feed_types_callback( $feed_types_list_of_supported_comment_feed_types_default ) {
    // Your code here.
    return $feed_types_list_of_supported_comment_feed_types_default;
}
add_filter( 'websub_supported_comment_feed_types', 'my_websub_supported_comment_feed_types_callback' );
```

## Parameters

- `$feed_types_list_of_supported_comment_feed_types_default` Other variable names: `$feed_types`

## Files

- [includes/functions.php:120](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/functions.php#L120)
```php
\apply_filters( 'websub_supported_comment_feed_types', $feed_types )
```



[← All Hooks](Hooks)
