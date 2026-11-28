
Fires after publishing an update to a hub.

## Auto-generated Example

```php
/**
 * Fires after publishing an update to a hub.
 *
 * @param array|\WP_Error $response 
 */
function my_websub_publish_update_response_callback( array|\WP_Error $response ) {
    // Your code here.
}
add_action( 'websub_publish_update_response', 'my_websub_publish_update_response_callback' );
```

## Parameters

- *`array|\WP_Error`* `$response` The HTTP response or WP_Error on failure.

## Files

- [includes/class-publisher.php:146](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-publisher.php#L146)
```php
\do_action( 'websub_publish_update_response', $response )
```



[← All Hooks](Hooks)
