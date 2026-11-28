
Fires when signature verification fails.

Per spec the content is locally ignored, but MAY be acknowledged with 2xx.

## Auto-generated Example

```php
/**
 * Fires when signature verification fails.
 * 
 * Per spec the content is locally ignored, but MAY be acknowledged with 2xx.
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
- *`string`* `$signature` The received signature.

## Files

- [includes/rest/class-subscriber-controller.php:234](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/rest/class-subscriber-controller.php#L234)
```php
\do_action( 'websub_signature_invalid', $subscription_id, $topic, $signature )
```



[← All Hooks](Hooks)
