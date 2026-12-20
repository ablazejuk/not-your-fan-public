# Privacy Policy for NYF

Last updated: Sunday, December 20, 2026

NYF ("us", "we", or "our") operates the Not Your Fan Chrome extension (the "Service").

This page informs you of our policies regarding the collection, use, and disclosure of personal data when you use our Service and the choices you have associated with that data.

## Information Collection And Use

The extension accesses Instagram follower and following information to provide its features. This information is stored locally in your browser and is not sent to servers operated by NYF.

Production versions of the extension may send limited product analytics to Mixpanel and error diagnostics to Sentry, as described below. These services receive data directly from the extension for the purposes of understanding feature usage and improving reliability.

## Access to Data

Our Chrome extension accesses your Instagram account to retrieve your followers and following lists. By granting access, you authorize the extension to view and display this information within the extension. The lists are saved locally in your browser and are not included in the Mixpanel analytics events or Sentry diagnostics described below.

## Product Analytics

The extension uses [Mixpanel](https://mixpanel.com/legal/privacy-policy/) to understand aggregate feature usage and improve the Service. When a relations refresh starts, the extension sends a `relations_refresh_started` event. When it finishes, the extension sends a `relations_refresh_completed` event with a success value and a coarse duration range.

These events use the fixed identifier `not-your-fan`, which is the same for all installations and does not distinguish individual users or installations. The event payloads do not intentionally include Instagram usernames or IDs, relationship lists or counts, profile URLs, CSV contents, cookies, or Instagram authentication information.

The Mixpanel request sets `ip=0` to ask Mixpanel not to use the request IP address to infer event properties such as geolocation. The request still travels over the internet, so Mixpanel's systems may receive technical connection data, including an IP address, as described in its policies.

## Error Diagnostics

The extension uses [Sentry](https://sentry.io/privacy/) in production to diagnose errors and improve reliability. Diagnostic events may include the error type and a sanitized stack trace, the extension version, the production environment, and the extension context (such as the popup or background process).

Before an event is sent, the extension removes exception messages, user information, request data, cookies, headers, breadcrumbs, and source-code context. Stack traces may retain extension source file paths, function names, and line numbers. Sentry may receive technical connection data as part of handling the request.

## Third-Party Services

The analytics and diagnostic data described above is sent to Mixpanel and Sentry, respectively. Their use and retention of data are governed by their own policies and service settings. Please review the [Mixpanel Privacy Statement](https://mixpanel.com/legal/privacy-policy/) and the [Sentry Privacy Policy](https://sentry.io/privacy/) for more information.

The extension currently does not provide an in-product setting to disable product analytics or error diagnostics.

## Data Retention

We do not store Instagram follower or following lists on servers operated by NYF. These lists are accessed when you use the extension and are saved locally in your browser. Analytics events and diagnostic data may be retained by Mixpanel and Sentry according to their respective policies and service settings.

## Security

We use HTTPS when transmitting data to Mixpanel and Sentry and take steps to limit the information included in analytics and diagnostic events.

## Changes To This Privacy Policy
We may update our Privacy Policy from time to time. You are advised to review this Privacy Policy periodically for any changes. Changes to this Privacy Policy are effective when they are posted on this page.

## Contact Us
If you have any questions about this Privacy Policy, please contact us:

andreyblazedev@gmail.com
