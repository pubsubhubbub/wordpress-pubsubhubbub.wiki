
Fires before sending a subscription request.

## Auto-generated Example

```php
/**
 * Fires before sending a subscription request.
 *
 * @param string $topic_url 
 * @param string $subscription_id 
 * @param string $hub_url 
 * @param string $requested_url 
 */
function my_websub_pre_{$mode}_callback( string $topic_url = null, string $subscription_id = null, string $hub_url = null, string $requested_url = null ) {
    // Your code here.
}
add_action( 'websub_pre_*', 'my_websub_pre_{$mode}_callback' );
```

## Parameters

- *`string`* `$topic_url` The topic URL sent to the hub (the discovered "self" URL, if any).
- *`string`* `$subscription_id` The subscription identifier.
- *`string`* `$hub_url` The hub URL.
- *`string`* `$requested_url` The topic URL that was passed in.

## Files

- [includes/class-subscriber.php:121](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/class-subscriber.php#L121)
```php
\do_action( 'websub_pre_' . $mode, $topic_url, $subscription_id, $hub_url, $requested_url )
```



[← All Hooks](Hooks)
