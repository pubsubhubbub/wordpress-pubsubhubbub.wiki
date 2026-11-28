
## class-publisher.php

- [~~`pubsubhubbub_comment_feed_urls`~~](pubsubhubbub_comment_feed_urls) **DEPRECATED** Use `websub_comment_feed_urls` instead
- [~~`pubsubhubbub_feed_urls`~~](pubsubhubbub_feed_urls) **DEPRECATED** Use `websub_feed_urls` instead
- [~~`pubsubhubbub_hub_urls`~~](pubsubhubbub_hub_urls) **DEPRECATED** Use `websub_hub_urls` instead
- [~~`pubsubhubbub_publish_update_response`~~](pubsubhubbub_publish_update_response) **DEPRECATED** Use `websub_publish_update_response` instead
- [`websub_comment_feed_urls`](websub_comment_feed_urls) Filter the list of comment feed URLs to publish to the hub.
- [`websub_feed_urls`](websub_feed_urls) Filter the list of feed URLs to publish to the hub for a post.
- [`websub_hub_urls`](websub_hub_urls) Filter the list of hub URLs to publish updates to.
- [`websub_publish_update_response`](websub_publish_update_response) Fires after publishing an update to a hub.

## class-subscriber-controller.php

- [`websub_denied`](websub_denied) Fires when a subscription is denied by the hub.
- [`websub_received`](websub_received) Fires when content is received from a hub.
- [`websub_signature_invalid`](websub_signature_invalid) Fires when the signature is missing or does not match.
- [`websub_signature_valid`](websub_signature_valid) Fires when signature verification succeeds.
- [`websub_subscription_secret`](websub_subscription_secret) Filter to get the secret for a subscription.
- [`websub_verified`](websub_verified) Fires when a subscription is verified.
- [`websub_verify_subscription`](websub_verify_subscription) Filter whether to accept a subscription verification.

## class-subscriber.php

- [`websub_lease_seconds`](websub_lease_seconds) Filter the requested lease duration.
- [`websub_pre_{$mode}`](websub_pre_{$mode}) Fires before sending a subscription request.
- [`websub_subscribe_args`](websub_subscribe_args) Filter subscription request arguments.
- [`websub_{$mode}`](websub_{$mode}) This action is documented in includes/class-subscriber.php

## deprecated.php

- [`pshb_feed_urls`](pshb_feed_urls)

## functions.php

- [~~`pubsubhubbub_show_discovery`~~](pubsubhubbub_show_discovery) **DEPRECATED** Use `websub_show_discovery` instead
- [~~`pubsubhubbub_show_discovery_for_comment_feed_types`~~](pubsubhubbub_show_discovery_for_comment_feed_types) **DEPRECATED** Use `websub_show_discovery_for_comment_feed_types` instead
- [~~`pubsubhubbub_show_discovery_for_feed_types`~~](pubsubhubbub_show_discovery_for_feed_types) **DEPRECATED** Use `websub_show_discovery_for_feed_types` instead
- [~~`pubsubhubbub_supported_comment_feed_types`~~](pubsubhubbub_supported_comment_feed_types) **DEPRECATED** Use `websub_supported_comment_feed_types` instead
- [~~`pubsubhubbub_supported_feed_types`~~](pubsubhubbub_supported_feed_types) **DEPRECATED** Use `websub_supported_feed_types` instead
- [`self_link`](self_link)
- [`websub_show_discovery`](websub_show_discovery) Filter whether to show WebSub discovery links.
- [`websub_show_discovery_for_comment_feed_types`](websub_show_discovery_for_comment_feed_types) Filter the list of comment feed types that show WebSub discovery.
- [`websub_show_discovery_for_feed_types`](websub_show_discovery_for_feed_types) Filter the list of feed types that show WebSub discovery.
- [`websub_supported_comment_feed_types`](websub_supported_comment_feed_types) Filter the list of supported comment feed types for WebSub.
- [`websub_supported_feed_types`](websub_supported_feed_types) Filter the list of supported feed types for WebSub.
