## Auto-generated Example

```php
/**
 * Callback function for the 'pubsubhubbub_feed_urls' filter.
 *
 * @param mixed $feed_urls 
 * @param mixed $post_id 
 * @return mixed The filtered value.
 */
function my_pubsubhubbub_feed_urls_callback( $feed_urls, $post_id ) {
    // Your code here.
    return $feed_urls;
}
add_filter( 'pubsubhubbub_feed_urls', 'my_pubsubhubbub_feed_urls_callback', 10, 2 );
```

## Parameters

- `$feed_urls`
- `$post_id`

## Files

- [includes/class-publisher.php:191](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-publisher.php#L191)
```php
\apply_filters( 'pubsubhubbub_feed_urls', $feed_urls, $post_id )
```



[← All Hooks](Hooks)
