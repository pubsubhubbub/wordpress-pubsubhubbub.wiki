
Filter to get the secret for a subscription.

Only called when the hub sent a signature.

## Auto-generated Example

```php
/**
 * Filter to get the secret for a subscription.
 * 
 * Only called when the hub sent a signature.
 *
 * @param string $secret 
 * @param string $subscription_id 
 * @return string The filtered value.
 */
function my_websub_subscription_secret_callback( string $secret, string $subscription_id ) {
    // Your code here.
    return $secret;
}
add_filter( 'websub_subscription_secret', 'my_websub_subscription_secret_callback', 10, 2 );
```

## Parameters

- *`string`* `$secret` The secret. Default empty.
- *`string`* `$subscription_id` The subscription identifier.

## Files

- [includes/rest/class-subscriber-controller.php:212](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/rest/class-subscriber-controller.php#L212)
```php
\apply_filters( 'websub_subscription_secret', '', $subscription_id )
```



[← All Hooks](Hooks)
