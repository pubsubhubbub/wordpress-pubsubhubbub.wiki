> **DEPRECATED**
> This hook was deprecated in version 4.0.0.
> Use `websub_show_discovery_for_comment_feed_types` instead.


Filter the list of comment feed types that show WebSub discovery.

## Auto-generated Example

```php
/**
 * Filter the list of comment feed types that show WebSub discovery.
 *
 * @param array  $feed_types_list_of_comment_feed_types 
 * @param string $4_0_0 
 * @param string $websub_show_discovery_for_comment_feed_types 
 * @return array The filtered value.
 */
function my_pubsubhubbub_show_discovery_for_comment_feed_types_callback( array $feed_types_list_of_comment_feed_types, string $4_0_0, string $websub_show_discovery_for_comment_feed_types ) {
    // Your code here.
    return $feed_types_list_of_comment_feed_types;
}
add_filter( 'pubsubhubbub_show_discovery_for_comment_feed_types', 'my_pubsubhubbub_show_discovery_for_comment_feed_types_callback', 10, 3 );
```

## Parameters

- *`array`* `$feed_types_list_of_comment_feed_types` Other variable names: `$array`
- *`string`* `$4_0_0`
- *`string`* `$websub_show_discovery_for_comment_feed_types`

## Files

- [includes/functions.php:55](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/functions.php#L55)
```php
\apply_filters_deprecated( 'pubsubhubbub_show_discovery_for_comment_feed_types', array( get_supported_comment_feed_types() ), '4.0.0', 'websub_show_discovery_for_comment_feed_types' )
```



[← All Hooks](Hooks)
