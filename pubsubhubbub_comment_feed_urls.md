## Auto-generated Example

```php
/**
 * Callback function for the 'pubsubhubbub_comment_feed_urls' filter.
 *
 * @param mixed $feed_urls 
 * @param mixed $comment_id 
 * @return mixed The filtered value.
 */
function my_pubsubhubbub_comment_feed_urls_callback( $feed_urls, $comment_id ) {
    // Your code here.
    return $feed_urls;
}
add_filter( 'pubsubhubbub_comment_feed_urls', 'my_pubsubhubbub_comment_feed_urls_callback', 10, 2 );
```

## Parameters

- `$feed_urls`
- `$comment_id`

## Files

- [includes/class-publisher.php:47](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-publisher.php#L47)
```php
\apply_filters( 'pubsubhubbub_comment_feed_urls', $feed_urls, $comment_id )
```



[← All Hooks](Hooks)
