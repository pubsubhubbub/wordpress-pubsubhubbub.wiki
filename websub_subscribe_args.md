
Filter subscription request arguments.

## Auto-generated Example

```php
/**
 * Filter subscription request arguments.
 *
 * @param array  $args 
 * @param string $topic_url 
 * @param string $subscription_id 
 * @return array The filtered value.
 */
function my_websub_subscribe_args_callback( array $args, string $topic_url, string $subscription_id ) {
    // Your code here.
    return $args;
}
add_filter( 'websub_subscribe_args', 'my_websub_subscribe_args_callback', 10, 3 );
```

## Parameters

- *`array`* `$args` The subscription arguments.
- *`string`* `$topic_url` The topic URL.
- *`string`* `$subscription_id` The subscription identifier.

## Files

- [includes/class-subscriber.php:81](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-subscriber.php#L81)
```php
\apply_filters( 'websub_subscribe_args', $args, $topic_url, $subscription_id )
```



[← All Hooks](Hooks)
