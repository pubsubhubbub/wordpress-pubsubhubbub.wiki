
Filter the list of hub URLs to publish updates to.

## Auto-generated Example

```php
/**
 * Filter the list of hub URLs to publish updates to.
 *
 * @param array $hub_urls 
 * @return array The filtered value.
 */
function my_websub_hub_urls_callback( array $hub_urls ) {
    // Your code here.
    return $hub_urls;
}
add_filter( 'websub_hub_urls', 'my_websub_hub_urls_callback' );
```

## Parameters

- *`array`* `$hub_urls` List of hub URLs.

## Files

- [includes/class-publisher.php:174](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-publisher.php#L174)
```php
\apply_filters( 'websub_hub_urls', $hub_urls )
```



[← All Hooks](Hooks)
