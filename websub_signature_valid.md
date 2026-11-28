
Fires when signature verification succeeds.

## Auto-generated Example

```php
/**
 * Fires when signature verification succeeds.
 *
 * @param string $subscription_id 
 * @param string $topic 
 */
function my_websub_signature_valid_callback( string $subscription_id, string $topic ) {
    // Your code here.
}
add_action( 'websub_signature_valid', 'my_websub_signature_valid_callback', 10, 2 );
```

## Parameters

- *`string`* `$subscription_id` The subscription identifier.
- *`string`* `$topic` The topic URL.

## Files

- [includes/rest/class-subscriber-controller.php:222](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/rest/class-subscriber-controller.php#L222)
```php
\do_action( 'websub_signature_valid', $subscription_id, $topic )
```



[← All Hooks](Hooks)
