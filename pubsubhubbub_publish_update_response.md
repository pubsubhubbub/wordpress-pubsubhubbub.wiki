> **DEPRECATED**
> This hook was deprecated in version 4.0.0.
> Use `websub_publish_update_response` instead.


Fires after publishing an update to a hub.

## Auto-generated Example

```php
/**
 * Fires after publishing an update to a hub.
 *
 * @param array|\WP_Error $response 
 * @param string          $4_0_0 
 * @param string          $websub_publish_update_response 
 */
function my_pubsubhubbub_publish_update_response_callback( array|\WP_Error $response, string $4_0_0, string $websub_publish_update_response ) {
    // Your code here.
}
add_action( 'pubsubhubbub_publish_update_response', 'my_pubsubhubbub_publish_update_response_callback', 10, 3 );
```

## Parameters

- *`array|\WP_Error`* `$response` The HTTP response or WP_Error on failure.
- *`string`* `$4_0_0`
- *`string`* `$websub_publish_update_response`

## Files

- [includes/class-publisher.php:144](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-publisher.php#L144)
```php
\do_action_deprecated( 'pubsubhubbub_publish_update_response', array( $response ), '4.0.0', 'websub_publish_update_response' )
```



[← All Hooks](Hooks)
