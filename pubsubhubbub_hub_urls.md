> **DEPRECATED**
> This hook was deprecated in version 4.0.0.
> Use `websub_hub_urls` instead.


Filter the list of hub URLs to publish updates to.

## Auto-generated Example

```php
/**
 * Filter the list of hub URLs to publish updates to.
 *
 * @param array  $hub_urls 
 * @param string $4_0_0 
 * @param string $websub_hub_urls 
 * @return array The filtered value.
 */
function my_pubsubhubbub_hub_urls_callback( array $hub_urls, string $4_0_0, string $websub_hub_urls ) {
    // Your code here.
    return $hub_urls;
}
add_filter( 'pubsubhubbub_hub_urls', 'my_pubsubhubbub_hub_urls_callback', 10, 3 );
```

## Parameters

- *`array`* `$hub_urls` List of hub URLs.
- *`string`* `$4_0_0`
- *`string`* `$websub_hub_urls`

## Files

- [includes/class-publisher.php:173](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-publisher.php#L173)
```php
\apply_filters_deprecated( 'pubsubhubbub_hub_urls', array( $hub_urls ), '4.0.0', 'websub_hub_urls' )
```



[← All Hooks](Hooks)
