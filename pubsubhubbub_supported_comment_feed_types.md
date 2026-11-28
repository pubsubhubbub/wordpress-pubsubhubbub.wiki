> **DEPRECATED**
> This hook was deprecated in version 4.0.0.
> Use `websub_supported_comment_feed_types` instead.


Filter the list of supported comment feed types for WebSub.

## Auto-generated Example

```php
/**
 * Filter the list of supported comment feed types for WebSub.
 *
 * @param array  $feed_types_list_of_supported_comment_feed_types_default 
 * @param string $4_0_0 
 * @param string $websub_supported_comment_feed_types 
 * @return array The filtered value.
 */
function my_pubsubhubbub_supported_comment_feed_types_callback( array $feed_types_list_of_supported_comment_feed_types_default, string $4_0_0, string $websub_supported_comment_feed_types ) {
    // Your code here.
    return $feed_types_list_of_supported_comment_feed_types_default;
}
add_filter( 'pubsubhubbub_supported_comment_feed_types', 'my_pubsubhubbub_supported_comment_feed_types_callback', 10, 3 );
```

## Parameters

- *`array`* `$feed_types_list_of_supported_comment_feed_types_default` Other variable names: `$string_list`
- *`string`* `$4_0_0`
- *`string`* `$websub_supported_comment_feed_types`

## Files

- [includes/functions.php:118](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/functions.php#L118)
```php
\apply_filters_deprecated( 'pubsubhubbub_supported_comment_feed_types', array( array( 'atom', 'rss2' ) ), '4.0.0', 'websub_supported_comment_feed_types' )
```



[← All Hooks](Hooks)
