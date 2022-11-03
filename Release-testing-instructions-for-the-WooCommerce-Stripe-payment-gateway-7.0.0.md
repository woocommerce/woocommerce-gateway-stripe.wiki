# Release testing instructions for the WooCommerce Stripe payment gateway 7.0.0

> ## Warning
>
> You will need a US-based account to test anything related to the new Stripe Link payment method. See the call for testing post for details.


## Stripe Link Payment Method

[Stripe Link](https://woocommerce.com/document/stripe/#stripe-link) payment method should work only for US-based accounts

### Updates to the express checkout section UI

| Old | New |
|:---:|:---:|
| <img width="1051" alt="Screenshot 2022-10-26 at 17 43 48" src="https://user-images.githubusercontent.com/8667118/198063414-59dee435-0ec4-495c-89bc-0f7372ae20b9.png"> | <img width="1046" alt="Screenshot 2022-10-26 at 17 34 42" src="https://user-images.githubusercontent.com/8667118/198063388-96a4921e-8c07-4799-91dd-2b148dffe7d4.png"> |

- Navigate to `WooCommerce` -> `Settings` -> `Payments` -> `Stripe`.
- Verify the Apple & Google Pay and Stripe Link are displayed in a separate section, `Express Checkouts`.
- Verify Stripe Link is available only when the Credit / Debit Card is activated.
- Verify enabling/disabling payment methods are fully functional on both the back-end and front-end.
- Navigate to `Apple & Google Pay` -> `Customize`.
- Verify the `Enable Apple Pay / Google Pay` is displayed in a separate section.
- Verify all the settings are saved and fully functional on both the back-end and front-end.


### StripeLink: Settings wording tweaks
In WooCommerce > Settings > Payments > Stripe > Advanced settings section:

* Make sure the phrasing in the advanced settings section matches the following screenshot:

<img width="787" alt="image" src="https://user-images.githubusercontent.com/13835680/199633870-bcda80b5-c48c-499a-8794-9840ab336396.png">


### StripeLink: Inbox notification

<img width="693" alt="Screenshot 2022-11-03 at 08 33 47" src="https://user-images.githubusercontent.com/82826872/199659957-cca2a4e6-8676-4eee-b592-92a1f8c41cfc.png">


Case 1

* Verify Stripe Link payment method is available
* Disable Stripe Link payment method if already enabled
* Verify the note is added to the Inbox section on `WooCommerce -> Home`

Case 2

* Delete the notification records with name `wc-stripe-upe-stripelink-note` from `wp_wc_admin_note_actions ` and `wp_wc_admin_notes ` in the database
* Disable UPE
* Verify the note is not added to the Inbox section on `WooCommerce -> Home`

Case 3

* Delete the notification records with name `wc-stripe-upe-stripelink-note` from `wp_wc_admin_note_actions ` and `wp_wc_admin_notes ` in the database
* Enable UPE
* Enable Stripe Link
* Verify the note is not added to the Inbox section on `WooCommerce -> Home`

### Restrict Link payment method to US merchants
* Setup the Stripe plugin using a US-based Stripe account (see call for testing post for API keys).
* enable the Link payment method
* Make sure you can successfully process a payment using the Link payment method
* Disable Link payment method
* Change the Stripe account to a non-US Stripe account.
* Link payment method should not be visible in admin 
* Link payment method should not be active on checkout page


### Stripe Link: Pre-fill first and last names on checkout

* Navigate to Settings -> Payment Methods and enable Link payment method.
* create an order, go to checkout page and complete all checkout fields. Select the 1-click payment under the credit card fields.
* finish the order
* create another order, go to checkout page and fill the email
* a pop-up should be shown to type the code — you can use the code 0 0 0 0 0 0 in test mode.
* first and last name should be filled for both billing and shipping address
* install [Blocks plugin](https://woocommerce.com/products/woocommerce-gutenberg-products-block/) and create a new checkout page using Blocks
* check if first and last name fields are filled also for blocks checkout page
* test the above scenarios for all options in `Woo -> Settings -> Shipping -> Shipping options -> Shipping destination`


### StripeLink: subscription support

**Scenario 1**
* Install [Woocommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/)
* Create a new subscription order and pay it using Link
* Payment should be completed
* The payment of renewal for the subscription should be processed without errors.
* In order to trigger subscription renewals, you can follow the steps [ [here](https://woocommerce.com/document/testing-subscription-renewal-payments/) ]

**Scenario 2**
* Create a new subscription with 1 day trial version order and pay it using Link
* Payment should be completed
* The payment for the subscription should be processed without errors after the trial ends.


