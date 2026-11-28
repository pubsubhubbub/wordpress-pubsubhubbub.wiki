> **DEPRECATED**
> This hook was deprecated in version 4.0.0.
> Use `websub_feed_urls` instead.


Filter the list of feed URLs to publish to the hub for a post.

## Auto-generated Example

```php
/**
 * Filter the list of feed URLs to publish to the hub for a post.
 *
 * @param array  $feed_urls 
 * @param int    $post_id 
 * @param string $websub_feed_urls 
 * @return array The filtered value.
 */
function my_pubsubhubbub_feed_urls_callback( array $feed_urls, int $post_id, string $websub_feed_urls ) {
    // Your code here.
    return $feed_urls;
}
add_filter( 'pubsubhubbub_feed_urls', 'my_pubsubhubbub_feed_urls_callback', 10, 3 );
```

## Parameters

- *`array`* `$feed_urls` List of feed URLs.
- *`int`* `$post_id` The post ID that triggered the publish.
- *`string`* `$websub_feed_urls`

## Files

- [includes/class-publisher.php:208](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-publisher.php#L208)
```php
\apply_filters_deprecated( 'pubsubhubbub_feed_urls', array( $feed_urls, $post_id ), '4.0.0', 'websub_feed_urls' )
```



[← All Hooks](Hooks)
