> **DEPRECATED**
> This hook was deprecated in version 4.0.0.
> Use `websub_comment_feed_urls` instead.


Filter the list of comment feed URLs to publish to the hub.

## Auto-generated Example

```php
/**
 * Filter the list of comment feed URLs to publish to the hub.
 *
 * @param array  $feed_urls 
 * @param int    $comment_id 
 * @param string $websub_comment_feed_urls 
 * @return array The filtered value.
 */
function my_pubsubhubbub_comment_feed_urls_callback( array $feed_urls, int $comment_id, string $websub_comment_feed_urls ) {
    // Your code here.
    return $feed_urls;
}
add_filter( 'pubsubhubbub_comment_feed_urls', 'my_pubsubhubbub_comment_feed_urls_callback', 10, 3 );
```

## Parameters

- *`array`* `$feed_urls` List of comment feed URLs.
- *`int`* `$comment_id` The comment ID that triggered the publish.
- *`string`* `$websub_comment_feed_urls`

## Files

- [includes/class-publisher.php:53](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-publisher.php#L53)
```php
\apply_filters_deprecated( 'pubsubhubbub_comment_feed_urls', array( $feed_urls, $comment_id ), '4.0.0', 'websub_comment_feed_urls' )
```



[← All Hooks](Hooks)
