> **DEPRECATED**
> This hook was deprecated in version 4.0.0.
> Use `websub_show_discovery` instead.


Filter whether to show WebSub discovery links.

## Auto-generated Example

```php
/**
 * Filter whether to show WebSub discovery links.
 *
 * @param bool   $show_discovery 
 * @param string $4_0_0 
 * @param string $websub_show_discovery 
 * @return bool The filtered value.
 */
function my_pubsubhubbub_show_discovery_callback( bool $show_discovery, string $4_0_0, string $websub_show_discovery ) {
    // Your code here.
    return $show_discovery;
}
add_filter( 'pubsubhubbub_show_discovery', 'my_pubsubhubbub_show_discovery_callback', 10, 3 );
```

## Parameters

- *`bool`* `$show_discovery` Whether to show discovery links.
- *`string`* `$4_0_0`
- *`string`* `$websub_show_discovery`

## Files

- [includes/functions.php:75](https://github.com/pubsubhubbub/wordpress-pubsubhubbub/blob/main/includes/functions.php#L75)
```php
\apply_filters_deprecated( 'pubsubhubbub_show_discovery', array( $show_discovery ), '4.0.0', 'websub_show_discovery' )
```



[← All Hooks](Hooks)
