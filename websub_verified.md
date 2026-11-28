
Fires when a subscription is verified.

## Auto-generated Example

```php
/**
 * Fires when a subscription is verified.
 *
 * @param string $subscription_id 
 * @param string $topic 
 * @param int    $lease_seconds 
 * @param mixed $string_mode_the_mode 
 */
function my_websub_verified_callback( string $subscription_id, string $topic, int $lease_seconds = null, $string_mode_the_mode ) {
    // Your code here.
}
add_action( 'websub_verified', 'my_websub_verified_callback', 10, 4 );
```

## Parameters

- *`string`* `$subscription_id` The subscription identifier.
- *`string`* `$topic` The topic URL.
- *`int|null`* `$lease_seconds` The lease duration in seconds, null for unsubscribe.
- `$string_mode_the_mode` Other variable names: `$mode`

## Files

- [includes/rest/class-subscriber-controller.php:184](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/rest/class-subscriber-controller.php#L184)
```php
\do_action( 'websub_verified', $subscription_id, $topic, $lease_seconds, $mode )
```



[← All Hooks](Hooks)
