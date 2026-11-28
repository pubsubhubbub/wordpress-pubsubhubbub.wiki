
Filter the list of comment feed URLs to publish to the hub.

## Auto-generated Example

```php
/**
 * Filter the list of comment feed URLs to publish to the hub.
 *
 * @param array $feed_urls 
 * @param int   $comment_id 
 * @return array The filtered value.
 */
function my_websub_comment_feed_urls_callback( array $feed_urls, int $comment_id ) {
    // Your code here.
    return $feed_urls;
}
add_filter( 'websub_comment_feed_urls', 'my_websub_comment_feed_urls_callback', 10, 2 );
```

## Parameters

- *`array`* `$feed_urls` List of comment feed URLs.
- *`int`* `$comment_id` The comment ID that triggered the publish.

## Files

- [includes/class-publisher.php:57](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-publisher.php#L57)
```php
\apply_filters( 'websub_comment_feed_urls', $feed_urls, $comment_id )
```



[← All Hooks](Hooks)
