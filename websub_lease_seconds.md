
Filter the requested lease duration.

## Auto-generated Example

```php
/**
 * Filter the requested lease duration.
 *
 * @param int    $seconds 
 * @param string $subscription_id 
 * @return int The filtered value.
 */
function my_websub_lease_seconds_callback( int $seconds, string $subscription_id ) {
    // Your code here.
    return $seconds;
}
add_filter( 'websub_lease_seconds', 'my_websub_lease_seconds_callback', 10, 2 );
```

## Parameters

- *`int`* `$seconds` The requested lease duration in seconds.
- *`string`* `$subscription_id` The subscription identifier.

## Files

- [includes/class-subscriber.php:125](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-subscriber.php#L125)
```php
\apply_filters( 'websub_lease_seconds', $args['lease_seconds'], $subscription_id )
```



[← All Hooks](Hooks)
