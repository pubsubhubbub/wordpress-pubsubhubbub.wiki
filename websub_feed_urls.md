
Filter the list of feed URLs to publish to the hub for a post.

## Auto-generated Example

```php
/**
 * Filter the list of feed URLs to publish to the hub for a post.
 *
 * @param array $feed_urls 
 * @param int   $post_id 
 * @return array The filtered value.
 */
function my_websub_feed_urls_callback( array $feed_urls, int $post_id ) {
    // Your code here.
    return $feed_urls;
}
add_filter( 'websub_feed_urls', 'my_websub_feed_urls_callback', 10, 2 );
```

## Parameters

- *`array`* `$feed_urls` List of feed URLs.
- *`int`* `$post_id` The post ID that triggered the publish.

## Files

- [includes/class-publisher.php:209](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-publisher.php#L209)
```php
\apply_filters( 'websub_feed_urls', $feed_urls, $post_id )
```



[← All Hooks](Hooks)
