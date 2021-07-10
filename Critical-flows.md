## Stripe Payment Gateway critical flows

We have identified what we consider to be our most critical user flows within the Stripe Payment Gateway. These flows will help us focus and prioritize our testing efforts.

These flows will continually evolve as the plugin evolves with flows updated, added or re-prioritized.


| User type | Area               | Flow Name                                  | Testing instructions |
|-----------|--------------------|--------------------------------------------|----------------------|
| Merchant  | Onboarding         | Manual plugin installation and setup       | ❌                   |
| Shopper   | Checkout           | Checkout with normal credit card           | ❌                   |
| Shopper   | Checkout           | Save card at checkout                      | ❌                   |
| Shopper   | Checkout           | Checkout with saved card                   | ❌                   |
| Shopper   | Checkout           | Checkout with SCA card                     | ❌                   |
| Shopper   | Checkout           | Checkout failures (with various cards)     | ❌                   |
| Shopper   | Checkout           | Checkout with Payment Request              | ❌                   |
| Shopper   | Checkout           | Checkout with Payment Request (3DS card)   | ❌                   |
| Shopper   | Payment methods    | Add new payment method                     | ❌                   |
| Shopper   | Payment methods    | Delete payment method                      | ❌                   |
| Merchant  | Order              | Manual capture                             | ❌                   |
| Merchant  | Order              | Full refund                                | ❌                   |
| Merchant  | Order              | Partial refunds (one, several)             | ❌                   |
| Merchant  | Order              | Refund failure                             | ❌                   |
| Shopper   | Subscriptions      | Purchase subscription product              | ❌                   |
| Shopper   | Subscriptions      | Purchaser free trial subscription          | ❌                   |
| Shopper   | Subscriptions      | Purchase multiple subscriptions            | ❌                   |
| Shopper   | Subscriptions      | Renew subscription                         | ❌                   |
| Shopper   | Subscriptions      | Change payment method to new card          | ❌                   |
| Shopper   | Subscriptions      | Change payment method to saved card        | ❌                   |
| Shopper   | Subscriptions      | Change default payment method              | ❌                   |
| Shopper   | Subscriptions      | Set default payment method                 | ❌                   |
| Merchant  | Subscriptions      | Renew subscription manually                | ❌                   |
| Merchant  | Subscriptions      | Renew subscription automatically           | ❌                   |
| Merchant  | WooCommerce Blocks | Create a cart page with the Cart Block     | ❌                   |
| Merchant  | WooCommerce Blocks | Create a cart page with the Checkout Block | ❌                   |
| Shopper   | WooCommerce Blocks | Checkout with normal credit card           | ❌                   |
| Shopper   | WooCommerce Blocks | Checkout with SCA card                     | ❌                   |
| Shopper   | WooCommerce Blocks | Checkout failures (with various cards)     | ❌                   |
| Shopper   | WooCommerce Blocks | Checkout with Payment Request              | ❌                   |
| Shopper   | WooCommerce Blocks | Save card at checkout                      | ❌                   |
| Shopper   | WooCommerce Blocks | Checkout with saved card                   | ❌                   |
| Shopper   | WooCommerce Blocks | Purchase subscription product              | ❌                   |
| Shopper   | WooCommerce Blocks | Purchaser free trial subscription          | ❌                   |
| Shopper   | WooCommerce Blocks | Purchase multiple subscriptions            | ❌                   |






