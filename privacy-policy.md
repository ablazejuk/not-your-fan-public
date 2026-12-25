# Privacy Policy for NYF

Last updated: Sunday, December 20, 2026

NYF ("us", "we", or "our") operates the Not Your Fan Chrome extension (the "Service").

This page informs you of our policies regarding the collection, use, and disclosure of personal data when you use our Service and the choices you have associated with that data.

## Information Collection And Use

The extension accesses Instagram follower and following information to provide its features. This information is stored locally in your browser and is not sent to servers operated by NYF.

Production versions of the extension can send limited product analytics to Mixpanel and error diagnostics to Sentry, as described below. Both are disabled by default. The extension asks for your consent before sending either category, and each choice can be changed at any time in Settings. Your choices are stored locally in your browser.

## Access to Data

Our Chrome extension accesses your Instagram account to retrieve your followers and following lists. By granting access, you authorize the extension to view and display this information within the extension. The lists are saved locally in your browser and are not included in the Mixpanel analytics events or Sentry diagnostics described below.

## Product Analytics

If you opt in to product analytics, the extension uses [Mixpanel](https://mixpanel.com/legal/privacy-policy/) to understand aggregate feature usage and improve the Service. It may send these events:

- `extension_opened`
- `relations_refresh_started` and `relations_refresh_completed` (completion includes success and a coarse duration range)
- `relations_list_viewed` and `relations_exported` (include the list category and whether the full, new, or removed segment was shown/exported)
- `relations_imported` (identifies only the ignored list)
- `users_ignored`, `users_unfollowed`, and `users_removed_from_list` (include a coarse count range; unfollow also includes whether all selected actions succeeded)
- `non_followers_sort_changed` (includes the selected sorting method)
- `verified_filter_changed` (includes whether verified users are shown)
- `profiles_opened` (includes the list category, segment, and a coarse count range)
- `selection_limit_reached` (indicates that selection exceeded ten, includes the list category, and sends the fixed `11+` bucket)

List categories are limited to followers, following, non-followers, ignored, and unavailable. Count ranges are coarse (`1-5`, `6-10`, or `11+`); profile-opening and unfollow counts are limited to `1-5` and `6-10`. The ignored list has no new/removed segment.

These events use the fixed identifier `not-your-fan`, which is the same for all installations and does not distinguish individual users or installations. Event payloads do not include Instagram usernames or IDs, relationship lists, exact relationship or selection counts, profile URLs, CSV contents, cookies, or Instagram authentication information.

The Mixpanel request sets `ip=0` to ask Mixpanel not to use the request IP address to infer event properties such as geolocation. The request still travels over the internet, so Mixpanel's systems may receive technical connection data, including an IP address, as described in its policies.

Mixpanel may also record technical request metadata, including the browser's raw User-Agent string, which can indicate the browser and operating system. This metadata comes from the network request, not from Instagram account data.

## Error Diagnostics

If you opt in to error diagnostics, the extension uses [Sentry](https://sentry.io/privacy/) in production to diagnose errors and improve reliability. Diagnostic events may include the error type and a sanitized stack trace, the extension version, the production environment, and the extension context (such as the popup or background process).

Before an event is sent, the extension removes exception messages, user information, request data, cookies, headers, breadcrumbs, and source-code context. Stack traces may retain extension source file paths, function names, and line numbers. Sentry may receive technical connection data, such as an IP address and browser User-Agent, as part of handling the request.

## Third-Party Services

The analytics and diagnostic data described above is sent to Mixpanel and Sentry, respectively. Their use and retention of data are governed by their own policies and service settings. Please review the [Mixpanel Privacy Statement](https://mixpanel.com/legal/privacy-policy/) and the [Sentry Privacy Policy](https://sentry.io/privacy/) for more information.

You can enable or disable Mixpanel analytics and Sentry diagnostics independently in the extension's Settings. Disabling either option stops future events of that category from being sent. This does not delete data already received by Mixpanel or Sentry; their use and retention of that data are governed by their own policies and service settings.

## Data Retention

We do not store Instagram follower or following lists on servers operated by NYF. These lists are accessed when you use the extension and are saved locally in your browser. Analytics events and diagnostic data may be retained by Mixpanel and Sentry according to their respective policies and service settings.

## Security

We use HTTPS when transmitting data to Mixpanel and Sentry and take steps to limit the information included in analytics and diagnostic events.

## Changes To This Privacy Policy
We may update our Privacy Policy from time to time. You are advised to review this Privacy Policy periodically for any changes. Changes to this Privacy Policy are effective when they are posted on this page.

## Contact Us
If you have any questions about this Privacy Policy, please contact us:

andreyblazedev@gmail.com
