## Stripe Payment Gateway critical flows

We have identified what we consider to be our most critical user flows within the Stripe Payment Gateway. These flows will help us focus and prioritize our testing efforts.

These flows will continually evolve as the plugin evolves with flows updated, added or re-prioritized.

- General instructions for testing critical flows can be found [here](/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions). These cover both the Classic (Non-UPE) and the Updated (UPE) Stripe's checkout experiences.
- Instructions specific for the Updated checkout experience (UPE) can be found [here](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-updated-checkout-experience-(PE)).


| User type | Area            | Flow Name                                            | Link to instructions | [E2E](https://github.com/woocommerce/woocommerce-gateway-stripe/tree/develop/tests/e2e) |
|-----------|-----------------|------------------------------------------------------|----------------------|-----|
| Merchant  | Setup           | Manual plugin installation and setup                 | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#manual-plugin-installation-and-setup) | ✅ |
| Merchant  | Setup           | Payment Request setup                                | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#payment-request-setup) | ✅ |
| Merchant  | Setup           | Webhooks setup                                       | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#webhooks-setup) | ✅ |
| Shopper   | Checkout        | Checkout with normal credit card                     | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-normal-credit-card) | ✅ |
| Shopper   | Checkout        | Save card at checkout                                | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#save-card-at-checkout) | ✅ |
| Shopper   | Checkout        | Checkout with saved card                             | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-saved-card) | ✅ |
| Shopper   | Checkout        | Checkout failures (with various cards)               | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-failures-with-various-cards) | ✅ |
| Shopper   | Checkout        | Checkout with SCA card                               | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-sca-card) | ✅ |
| Shopper   | Checkout        | Checkout failure with SCA card                       | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-failure-with-sca-card) | ✅ |
| Shopper   | Checkout        | Checkout with Payment Request                        | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-payment-request) | ❌ |
| Shopper   | Payment methods | Add new payment method                               | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#add-a-new-payment-method) |
| Shopper   | Payment methods | Delete payment method                                | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#delete-a-saved-payment-method) |
| Merchant  | Order           | Manual capture                                       | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#manual-capture) |
| Merchant  | Order           | Full refund                                          | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#full-refund) | ✅ |
| Merchant  | Order           | Partial refunds (one, several)                       | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#partial-refund) |
| Merchant  | Order           | Refund failure                                       | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#refund-failure) |
| Shopper   | Subscriptions   | Purchase subscription product                        | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#purchase-subscription-product) | ✅ |
| Shopper   | Subscriptions   | Purchaser free trial subscription                    | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#purchase-free-trial-subscription) |
| Shopper   | Subscriptions   | Purchase multiple subscriptions (same schedule)      | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#purchase-multiple-subscriptions-same-schedule) |
| Shopper   | Subscriptions   | Purchase multiple subscriptions (differing schedules)| [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#purchase-multiple-subscriptions-differing-schedules) |
| Shopper   | Subscriptions   | Renew subscription                                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#renew-subscription) | ✅ |
| Shopper   | Subscriptions   | Change payment method to new card                    | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#change-payment-method-to-new-card) |
| Shopper   | Subscriptions   | Change payment method to saved card                  | [doc](hhttps://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#change-payment-method-to-saved-card) |
| Shopper   | Subscriptions   | Set default payment method                           | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#set-default-payment-method) |
| Shopper   | Subscriptions   | Change default payment method                        | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#change-default-payment-method) |
| Merchant  | Subscriptions   | Renew subscription automatically                     | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#renew-subscription-automatically) |
| Merchant  | Subscriptions   | Renew subscription manually                          | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#renew-subscription-manually) |
| Shopper   | APMs            | Checkout with iDEAL                                  | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-ideal) |
| Shopper   | APMs            | Checkout with Sofort                                 | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-sofort) |
| Shopper   | APMs            | Checkout with giropay                                | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-giropay) |
| Shopper   | APMs            | Checkout with EPS                                    | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-eps) |
| Shopper   | APMs            | Checkout with Bancontact                             | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-bancontact) |
| Shopper   | APMs            | Checkout with Przelewy24                             | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-przelewy24) |
| Shopper   | APMs            | Checkout with SEPA (Direct debit payment)            | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-sepa-direct-debit-payment) |
| Shopper   | APMs            | Checkout with Multibanco                             | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-multibanco) |
| Shopper   | APMs            | Checkout with Alipay                                 | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-alipay) |
| Shopper   | APMs            | Checkout with Boleto                                 | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-boleto) |
| Shopper   | APMs            | Checkout with OXXO                                   | [doc](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions#checkout-with-oxxo) |


