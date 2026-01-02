
Filter the list of comment feed types that show WebSub discovery.

## Auto-generated Example

```php
/**
 * Filter the list of comment feed types that show WebSub discovery.
 *
 * @param mixed $feed_types_list_of_comment_feed_types 
 * @return mixed The filtered value.
 */
function my_websub_show_discovery_for_comment_feed_types_callback( $feed_types_list_of_comment_feed_types ) {
    // Your code here.
    return $feed_types_list_of_comment_feed_types;
}
add_filter( 'websub_show_discovery_for_comment_feed_types', 'my_websub_show_discovery_for_comment_feed_types_callback' );
```

## Parameters

- `$feed_types_list_of_comment_feed_types` Other variable names: `$supported_comment_feed_types`

## Files

- [includes/functions.php:58](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/functions.php#L58)
```php
\apply_filters( 'websub_show_discovery_for_comment_feed_types', $supported_comment_feed_types )
```



[← All Hooks](Hooks)
