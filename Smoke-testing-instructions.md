These instructions are intended for the Release Lead to run after simulating a release via `woorelease`, and before executing the actual release.

All the smoke tests are derived from the [Critical Flows](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows) and will always be a subset of those; we're just making sure the release has been properly bundled.

In addition to everything mentioned here the Release Lead should also test any bug fixes added after the manual testing cycle.


## Stripe Payment Gateway pre-release smoke tests

> **Note:** Some of these tests can be performed with one transactions. For example, if you have a 3DS card saved you can perform the "Checkout with saved card" and "Checkout with SCA card" smoke tests with 1 purchase.

| User type | Area               | Flow Name                                      | Link to instructions |
|-----------|--------------------|------------------------------------------------|----------------------|
| Merchant  | Onboarding         | Manual plugin update                           | N/A                  |
| Shopper   | Checkout           | Checkout with normal credit card               | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-normal-credit-card) |
| Shopper   | Checkout           | Checkout with saved card                       | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-saved-card) |
| Shopper   | Checkout           | Checkout with SCA card                         | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-sca-card) |
| Shopper   | Checkout           | Checkout failures (with one of the error cards)| [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-failures-with-various-cards) |
| Shopper   | Checkout           | Checkout with Payment Request                  | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-payment-request) |
| Shopper   | Checkout           | Checkout with Payment Request (3DS card)       | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-3ds-card) |
| Merchant  | Order              | Full refund                                    | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#full-refund) |
| Shopper   | Subscriptions      | Purchase subscription product                  | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#purchase-subscription-product) |
| Shopper   | Subscriptions      | Renew subscription                             | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#renew-subscription) |
| Merchant  | WooCommerce Blocks | Create a Cart page with the Cart Block         | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-create-a-cart-page-with-the-cart-block) |
| Merchant  | WooCommerce Blocks | Create a Checkout page with the Checkout Block | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-create-a-checkout-page-with-the-checkout-block) |
| Shopper   | WooCommerce Blocks | Checkout with normal credit card               | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-checkout-with-normal-credit-card) |
| Shopper   | WooCommerce Blocks | Checkout with SCA card                         | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-checkout-with-sca-card) |
| Shopper   | WooCommerce Blocks | Checkout failures (with one of the error cards)| [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-checkout-failures-with-various-cards) |
| Shopper   | WooCommerce Blocks | Checkout with Payment Request                  | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-checkout-with-payment-request-button) |
| Shopper   | WooCommerce Blocks | Checkout with saved card                       | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-checkout-with-saved-card) |
| Shopper   | WooCommerce Blocks | Purchase subscription product                  | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-purchase-subscription-product) |

