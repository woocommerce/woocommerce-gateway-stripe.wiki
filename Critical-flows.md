## Stripe Payment Gateway critical flows

We have identified what we consider to be our most critical user flows within the Stripe Payment Gateway. These flows will help us focus and prioritize our testing efforts.

These flows will continually evolve as the plugin evolves with flows updated, added or re-prioritized.


| User type | Area               | Flow Name                                      | Testing instructions | Link to instructions |
|-----------|--------------------|------------------------------------------------|----------------------|----------------------|
| Merchant  | Onboarding         | Manual plugin installation and setup           | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#manual-plugin-installation-and-setup) |
| Shopper   | Checkout           | Checkout with normal credit card               | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-normal-credit-card) |
| Shopper   | Checkout           | Save card at checkout                          | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#save-card-at-checkout) |
| Shopper   | Checkout           | Checkout with saved card                       | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-saved-card) |
| Shopper   | Checkout           | Checkout with SCA card                         | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-sca-card) |
| Shopper   | Checkout           | Checkout failures (with various cards)         | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-failures-with-various-cards) |
| Shopper   | Checkout           | Checkout with Payment Request                  | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-payment-request) |
| Shopper   | Checkout           | Checkout with Payment Request (3DS card)       | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-3ds-card) |
| Shopper   | Payment methods    | Add new payment method                         | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#add-new-payment-method) |
| Shopper   | Payment methods    | Delete payment method                          | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#delete-payment-method) |
| Merchant  | Order              | Manual capture                                 | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#manual-capture) |
| Merchant  | Order              | Full refund                                    | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#full-refund) |
| Merchant  | Order              | Partial refunds (one, several)                 | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#partial-refund) |
| Merchant  | Order              | Refund failure                                 | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#refund-failure) |
| Shopper   | Subscriptions      | Purchase subscription product                  | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#purchase-subscription-product) |
| Shopper   | Subscriptions      | Purchaser free trial subscription              | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#purchase-free-trial-subscription) |
| Shopper   | Subscriptions      | Purchase multiple subscriptions                | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#purchase-multiple-subscriptions) |
| Shopper   | Subscriptions      | Renew subscription                             | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#renew-subscription) |
| Shopper   | Subscriptions      | Change payment method to new card              | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#change-payment-method-to-new-card) |
| Shopper   | Subscriptions      | Change payment method to saved card            | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#change-payment-method-to-saved-card) |
| Shopper   | Subscriptions      | Change default payment method                  | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#change-default-payment-method) |
| Shopper   | Subscriptions      | Set default payment method                     | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#set-default-payment-method) |
| Merchant  | Subscriptions      | Renew subscription manually                    | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#renew-subscription-manually) |
| Merchant  | Subscriptions      | Renew subscription automatically               | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#renew-subscription-automatically) |
| Merchant  | WooCommerce Blocks | Create a Cart page with the Cart Block         | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#blocks-create-a-cart-page-with-the-cart-block) |
| Merchant  | WooCommerce Blocks | Create a Checkout page with the Checkout Block | ✅               | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#blocks-create-a-checkout-page-with-the-checkout-block) |
| Shopper   | WooCommerce Blocks | Checkout with normal credit card               | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#blocks-checkout-with-normal-credit-card) |
| Shopper   | WooCommerce Blocks | Checkout with SCA card                         | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#blocks-checkout-with-sca-card) |
| Shopper   | WooCommerce Blocks | Checkout failures (with various cards)         | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#blocks-checkout-failures-with-various-cards) |
| Shopper   | WooCommerce Blocks | Checkout with Payment Request                  | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#blocks-checkout-with-payment-request-button) |
| Shopper   | WooCommerce Blocks | Save card at checkout                          | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#blocks-save-card-at-checkout) |
| Shopper   | WooCommerce Blocks | Checkout with saved card                       | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#blocks-checkout-with-saved-card) |
| Shopper   | WooCommerce Blocks | Purchase subscription product                  | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#blocks-purchase-subscription-product) |
| Shopper   | WooCommerce Blocks | Purchase free trial subscription               | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#blocks-purchase-free-trial-subscription) |
| Shopper   | WooCommerce Blocks | Purchase multiple subscriptions                | ✅                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#blocks-purchase-multiple-subscriptions) |
| Shopper | APMs | Checkout with iDEAL      | ✅ | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-ideal) |
| Shopper | APMs | Checkout with Sofort     | ✅ | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-sofort) |
| Shopper | APMs | Checkout with giropay    | ✅ | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-giropay) |
| Shopper | APMs | Checkout with EPS        | ✅ | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-eps) |
| Shopper | APMs | Checkout with Bancontact | ✅ | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-bancontact) |
| Shopper | APMs | Checkout with Przelewy24 | ✅ | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-przelewy24) |
| Shopper | APMs | Checkout with SEPA       | ✅ | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-sepa) |
| Shopper | APMs | Checkout with Multibanco | ✅ | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-multibanco) |
| Shopper | APMs | Checkout with Alipay.    | ✅ | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-alipay) |




