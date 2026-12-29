# Cloud_html_code

A responsive starter landing page for independent website, Google Workspace, and cloud service offerings. It is not affiliated with or endorsed by Google.

## Current payment status

The page is a static preview only. Bybit Pay checkout is intentionally disabled: no payment is requested or collected. Live payments require approved Bybit merchant access and implementation against the official account-specific API documentation.

## Before launch

1. Replace the example service descriptions with the services you actually offer, and add confirmed prices/currency if applicable.
2. Obtain Bybit Pay merchant access and follow the official integration documentation for your account.
3. Implement checkout creation and payment-status verification on a server. Keep API credentials in the hosting provider's secret store; never put them in browser code or commit them to this repository.
4. Verify payment notifications using Bybit's documented signature rules and confirm payment status server-side before fulfilling an order.
5. Add your business contact, terms, privacy notice, and refund policy, then test in the provider's approved test environment before accepting payments.

`index.html` has no runtime dependencies and can be previewed locally or hosted as a static site. A static host alone cannot safely hold merchant secrets or verify payment callbacks, so it is not sufficient for live Bybit Pay checkout.
