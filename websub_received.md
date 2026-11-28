
Fires when content is received from a hub.

## Auto-generated Example

```php
/**
 * Fires when content is received from a hub.
 *
 * @param string $subscription_id 
 * @param string $topic 
 * @param string $content 
 * @param string $content_type 
 */
function my_websub_received_callback( string $subscription_id, string $topic, string $content, string $content_type ) {
    // Your code here.
}
add_action( 'websub_received', 'my_websub_received_callback', 10, 4 );
```

## Parameters

- *`string`* `$subscription_id` The subscription identifier.
- *`string`* `$topic` The topic URL.
- *`string`* `$content` The content body.
- *`string`* `$content_type` The content type.

## Files

- [includes/rest/class-subscriber-controller.php:250](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/rest/class-subscriber-controller.php#L250)
```php
\do_action( 'websub_received', $subscription_id, $topic, $content, $request->get_content_type()['value'] ?? '' )
```



[← All Hooks](Hooks)
