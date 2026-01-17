
Fires when a subscription request succeeds.

## Auto-generated Example

```php
/**
 * Fires when a subscription request succeeds.
 *
 * @param string   $topic_url 
 * @param string   $subscription_id 
 * @param WP_Error $error 
 */
function my_websub_{$mode}_callback( string $topic_url = null, string $subscription_id = null, WP_Error $error = null ) {
    // Your code here.
}
add_action( 'websub_*', 'my_websub_{$mode}_callback' );
```

## Parameters

- *`string`* `$topic_url` The topic URL.
- *`string`* `$subscription_id` The subscription identifier.
- *`WP_Error`* `$error` The error object.

## Files

- [includes/class-subscriber.php:152](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-subscriber.php#L152)
```php
\do_action( 'websub_' . $mode . '_error', $topic_url, $subscription_id, $response )
```

- [includes/class-subscriber.php:167](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-subscriber.php#L167)
```php
\do_action( 'websub_' . $mode . '_success', $topic_url, $subscription_id, $response )
```

- [includes/class-subscriber.php:184](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-subscriber.php#L184)
```php
\do_action( 'websub_' . $mode . '_error', $topic_url, $subscription_id, $error )
```



[← All Hooks](Hooks)
