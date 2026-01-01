## Auto-generated Example

```php
/**
 * Callback function for the 'pubsubhubbub_hub_urls' filter.
 *
 * @param mixed $hub_urls 
 * @return mixed The filtered value.
 */
function my_pubsubhubbub_hub_urls_callback( $hub_urls ) {
    // Your code here.
    return $hub_urls;
}
add_filter( 'pubsubhubbub_hub_urls', 'my_pubsubhubbub_hub_urls_callback' );
```

## Parameters

- `$hub_urls`

## Files

- [includes/class-publisher.php:150](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-publisher.php#L150)
```php
\apply_filters( 'pubsubhubbub_hub_urls', $hub_urls )
```



[← All Hooks](Hooks)
