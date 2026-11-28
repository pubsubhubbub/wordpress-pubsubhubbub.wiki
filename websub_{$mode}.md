
This action is documented in includes/class-subscriber.php

## Auto-generated Example

```php
/**
 * This action is documented in includes/class-subscriber.php.
 *
 * @param string   $topic_url 
 * @param string   $subscription_id 
 * @param WP_Error $error 
 * @param string   $requested_url 
 */
function my_websub_{$mode}_callback( string $topic_url = null, string $subscription_id = null, WP_Error $error = null, string $requested_url = null ) {
    // Your code here.
}
add_action( 'websub_*', 'my_websub_{$mode}_callback' );
```

## Parameters

- *`string`* `$topic_url` The topic URL sent to the hub.
- *`string`* `$subscription_id` The subscription identifier.
- *`WP_Error`* `$error` The error object.
- *`string`* `$requested_url` The topic URL that was passed in.

## Files

- [includes/class-subscriber.php:168](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-subscriber.php#L168)
```php
\do_action( 'websub_' . $mode . '_error', $topic_url, $subscription_id, $response, $requested_url )
```

- [includes/class-subscriber.php:184](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-subscriber.php#L184)
```php
\do_action( 'websub_' . $mode . '_success', $topic_url, $subscription_id, $response, $requested_url )
```

- [includes/class-subscriber.php:202](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-subscriber.php#L202)
```php
\do_action( 'websub_' . $mode . '_error', $topic_url, $subscription_id, $error, $requested_url )
```



[← All Hooks](Hooks)
