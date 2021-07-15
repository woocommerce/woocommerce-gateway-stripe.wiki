## Enabling Test Mode

You'll need to log into your [Stripe Account](https://dashboard.stripe.com) to find your API keys. To find the API keys, first toggle the **View test data** checkbox, and you'll see your test API keys on the front page.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/13835680/125728530-972e8da9-2a13-495f-b936-2ee85f03af00.png">

Follow the [instructions in our official documentation](https://docs.woocommerce.com/document/stripe/#test-mode) to enable test mode in your store.

All of the test flows should be executed while the WooCommerce Stripe Payment Gateway is in Test Mode. If Live Mode is ever required it will be noted explicitly in the testing instructions.

## Finding your webhook secret

Please follow the instructions in our [official documentation](https://docs.woocommerce.com/document/stripe/#webhooks).

## Plugin setup

You must enable Test Mode and set your API keys and webhook secret in the plugin settings. You'll find the plugin settings in **WooCommerce > Settings > Payments > Stripe — Credit Card (Stripe)**.

To successfully complete some of the tests after you set up the WooCommerce Stripe Payment Gateway the site must be served with a publicly accessible URL (HTTPS is required for some tests, e.g. Payment Request Buttons).

## Testing with WooCommerce Blocks

Some of the [Critical Flows](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows) need to be tested with the WooCommerce Blocks plugin. Those Blocks flows have corresponding flows running on the default cart and checkout pages. To test the flows with WooCommerce Blocks:

1. Install latest version of [WooCommerce Blocks](https://wordpress.org/plugins/woo-gutenberg-products-block/) on the site.
2. Create a custom page on the site, add Cart and Checkout blocks to it and publish the page.
3. Follow the instructions for corresponding Critical flows but use the page you just created for purchases on behalf of the Shopper.

## Resources and mock data

* US address (Automattic’s address): 60 29th Street #343 San Francisco, CA 94110
* UK address (Automattic’s address): 100 New Bridge Street London, EC4V 6JA
* Stripe test cards: https://stripe.com/docs/testing#cards 
* Cards and mock data for testing disputes: https://stripe.com/docs/testing#disputes
* Plugin page on WordPress.org: https://wordpress.org/plugins/woocommerce-gateway-stripe/ 
* Older versions of the plugin (at the bottom of the page) on WordPress.org: https://wordpress.org/plugins/woocommerce-gateway-stripe/advanced/