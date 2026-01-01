## Auto-generated Example

```php
/**
 * Callback function for the 'pshb_feed_urls' filter.
 *
 * @param mixed $feed_urls 
 * @return mixed The filtered value.
 */
function my_pshb_feed_urls_callback( $feed_urls ) {
    // Your code here.
    return $feed_urls;
}
add_filter( 'pshb_feed_urls', 'my_pshb_feed_urls_callback' );
```

## Parameters

- `$feed_urls`

## Files

- [includes/deprecated.php:122](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/deprecated.php#L122)
```php
apply_filters( 'pshb_feed_urls', $feed_urls )
```



[← All Hooks](Hooks)
