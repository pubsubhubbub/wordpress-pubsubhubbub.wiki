
Fires when the signature is missing or does not match.

The content is ignored, but acknowledged with 2xx, as the spec allows.

## Auto-generated Example

```php
/**
 * Fires when the signature is missing or does not match.
 * 
 * The content is ignored, but acknowledged with 2xx, as the spec allows.
 *
 * @param string $subscription_id 
 * @param string $topic 
 * @param string $signature 
 */
function my_websub_signature_invalid_callback( string $subscription_id, string $topic, string $signature ) {
    // Your code here.
}
add_action( 'websub_signature_invalid', 'my_websub_signature_invalid_callback', 10, 3 );
```

## Parameters

- *`string`* `$subscription_id` The subscription identifier.
- *`string`* `$topic` The topic URL.
- *`string`* `$signature` The received signature, empty if missing.

## Files

- [includes/rest/class-subscriber-controller.php:228](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/rest/class-subscriber-controller.php#L228)
```php
\do_action( 'websub_signature_invalid', $subscription_id, $topic, (string) $signature )
```



[← All Hooks](Hooks)
