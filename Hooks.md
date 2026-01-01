
## class-publisher.php

- [`pubsubhubbub_comment_feed_urls`](pubsubhubbub_comment_feed_urls)
- [`pubsubhubbub_feed_urls`](pubsubhubbub_feed_urls)
- [`pubsubhubbub_hub_urls`](pubsubhubbub_hub_urls)
- [`pubsubhubbub_publish_update_response`](pubsubhubbub_publish_update_response)

## class-subscriber-controller.php

- [`websub_denied`](websub_denied) Fires when a subscription is denied by the hub.
- [`websub_received`](websub_received) Fires when content is received from a hub.
- [`websub_signature_invalid`](websub_signature_invalid) Fires when signature verification fails.
- [`websub_signature_valid`](websub_signature_valid) Fires when signature verification succeeds.
- [`websub_subscription_secret`](websub_subscription_secret) Filter to get the secret for a subscription.
- [`websub_verified`](websub_verified) Fires when a subscription is verified.
- [`websub_verify_subscription`](websub_verify_subscription) Filter whether to accept a subscription verification.

## class-subscriber.php

- [`websub_lease_seconds`](websub_lease_seconds) Filter the requested lease duration.
- [`websub_pre_{$mode}`](websub_pre_{$mode}) Fires before sending a subscription request.
- [`websub_subscribe_args`](websub_subscribe_args) Filter subscription request arguments.
- [`websub_{$mode}`](websub_{$mode}) Fires when a subscription request succeeds.

## deprecated.php

- [`pshb_feed_urls`](pshb_feed_urls)

## functions.php

- [`pubsubhubbub_show_discovery`](pubsubhubbub_show_discovery)
- [`pubsubhubbub_show_discovery_for_comment_feed_types`](pubsubhubbub_show_discovery_for_comment_feed_types)
- [`pubsubhubbub_show_discovery_for_feed_types`](pubsubhubbub_show_discovery_for_feed_types)
- [`pubsubhubbub_supported_comment_feed_types`](pubsubhubbub_supported_comment_feed_types)
- [`pubsubhubbub_supported_feed_types`](pubsubhubbub_supported_feed_types)
- [`self_link`](self_link)
