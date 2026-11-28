## Auto-generated Example

```php
/**
 * Callback function for the 'self_link' filter.
 *
 * @param mixed $set_url_scheme 
 * @return mixed The filtered value.
 */
function my_self_link_callback( $set_url_scheme ) {
    // Your code here.
    return $set_url_scheme;
}
add_filter( 'self_link', 'my_self_link_callback' );
```

## Parameters

- `$set_url_scheme`

## Files

- [includes/functions.php:86](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/functions.php#L86)
```php
\apply_filters( 'self_link', \set_url_scheme( \sprintf( 'http://%s%s', $host, $request_uri ) ) )
```



[← All Hooks](Hooks)
