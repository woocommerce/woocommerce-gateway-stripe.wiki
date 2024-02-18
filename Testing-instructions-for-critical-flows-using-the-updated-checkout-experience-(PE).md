## How to test the new checkout experience - Payment Element (PE)

### Background

The new checkout experience uses Stripe's Payment Element on the checkout page. This mode is abbreviated PE, previously known as Universal Payment Element or UPE. Please read "PE element" as this alternative flow and "PE payment methods" as the payment methods supported under this flow.

| Block checkout | Shorcode checkout |
|---|---|
| <img width="310" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/86136ff7-f922-49d5-8175-5347755b8027"> | <img width="310" alt="PE shortcode checkout" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/756fdd9d-b844-4b49-8580-92294ff4135a"> |


## Test activating PE enables the correct payment methods.

1. Disable the Updated Checkout Experience.
    * Go to **Stripe settings > Settings tab > Advanced settings**, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=settings`
    * Uncheck the checkbox labeled "Enable the updated checkout experience" and save.
    <img width="700" alt="Enabling PE" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/137d71c3-4081-4656-8fec-f9cc02b65c22">
2. Go to **Stripe settings > Payment Methods tab** at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods`
3. Note which payment method types are enabled.
4. Enable the Updated Checkout Experience.
    * Go to **Stripe settings > Settings tab > Advanced settings**, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=settings`
    * Check off the checkbox labeled "Enable the updated checkout experience" and save.
6. Go to the **Payment Methods tab**.
7. Confirm that the enabled payment method types match those that were enabled when the Updated Checkout experience was disabled. Ignore Multibanco and Alipay, as these methods aren't supported by PE.
8. Toggle a few payment method types and note which ones were enabled.
9. Disable the Updated Checkout Experience, as instructed in step #1.
10. Click **Disable** in the modal that should show up.
11. Confirm that the enabled payment method types match those that were enabled when the Updated Checkout experience was enabled. Ignore Multibanco and Alipay.


## Test the checkout PE reasonably matches the current theme

Install and activate several WordPress themes and check for both the block and shortcode checkouts:
* CSS rules are read from the theme and passed to the PE iFrame on the checkout page.
* The selected payment method in the PE should have the same color as the place order button.
* The text inputs in the UPE element should have the same background and border colors as the rest of the inputs on the page.

## Critical flows for PE

> **Note:** Ensure the **updated checkout experience** (PE) is enabled.

Please go through the critical flows below. Note this list is slightly different from the [critical flows](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience) page, and there are more tests at the bottom.

### Shopper

* [Checkout with normal credit card](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-normal-credit-card)
* [Save card at checkout](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#save-card-at-checkout)
* [Checkout with saved card](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-saved-card)
* [Checkout with SCA card](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-sca-card)
* [Checkout failures (with various cards)](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-failures-with-various-cards)
* [Checkout with Payment Request](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-payment-request)
* [Add new payment method](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#add-new-payment-method)
* [Delete payment method](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#delete-payment-method)

### Merchant

* [Manual capture](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#manual-capture) - Note: With manual capture enabled, "card" will be the only UPE method available regardless of what is chosen in the admin. While this is counter-intuitive and may seem like a bug, it is expected behavior _for now_.
* [Full refund](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#full-refund)
* [Partial refund](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#partial-refund)
* [Refund failure](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#refund-failure)

### Shopper (subscriptions)

* [Purchase subscription product](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#purchase-subscription-product)
* [Purchaser free trial subscription](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#purchase-free-trial-subscription)
* [Purchase multiple subscriptions (same schedule)](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#purchase-multiple-subscriptions-same-schedule)
* [Purchase multiple subscriptions (differing schedules)](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#purchase-multiple-subscriptions-differing-schedules)
* [Renew subscription](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#renew-subscription)
* [Change payment method to new card](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#change-payment-method-to-new-card)
* [Change payment method to saved card](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#change-payment-method-to-saved-card)
* [Set default payment method](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#set-default-payment-method)
* [Change default payment method](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#change-default-payment-method)

### Merchant (subscriptions)

* [Renew subscription automatically](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#renew-subscription-automatically)
* [Renew subscription manually](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#renew-subscription-manually)

### Blocks: Merchant

* [Blocks: Create a Cart page with the Cart Block](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-create-a-cart-page-with-the-cart-block)
* [Blocks: Create a Checkout page with the Checkout Block](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-create-a-checkout-page-with-the-checkout-block)

### Blocks: Shopper

* [Blocks: Checkout with normal credit card](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-checkout-with-normal-credit-card)
* [Blocks: Checkout with SCA card](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-checkout-with-sca-card)
* [Blocks: Checkout failures (with various cards)](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-checkout-failures-with-various-cards)
* [Blocks: Checkout with Payment Request](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-checkout-with-payment-request-button)
* [Blocks: Save card at checkout](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-save-card-at-checkout)
* [Blocks: Checkout with saved card](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-checkout-with-saved-card)
* [Blocks: Purchase subscription product](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-purchase-subscription-product)
* [Blocks: Purchase free trial subscription](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-purchase-free-trial-subscription)
* [Blocks: Purchase multiple subscriptions](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#blocks-purchase-multiple-subscriptions)

### Alternative Payment Methods (APMs)

> **Note:** Make sure to enable the payment methods below under the "Payment methods tab**, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods`.

* [Checkout with iDEAL](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-ideal)
* [Checkout with Sofort](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-sofort)
* [Checkout with Giropay](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-giropay)
* [Checkout with EPS](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-eps)
* [Checkout with Bancontact](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-bancontact)
* [Checkout with Przelewy24](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-przelewy24)
* [Checkout with SEPA](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-sepa)

## Test SEPA Subscriptions

1. Ensure the **updated checkout experience** (PE) is enabled.
2. Ensure SEPA Direct Debit is enabled.
3. Follow the instructions in [checkout with SEPA](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-sepa) to be able to listen to webhooks and accept SEPA orders.
4. Repeat the [Shopper (subscriptions)](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#shopper-subscriptions) tests with SEPA instead of card.
5. Repeat the [Merchant (subscriptions)](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#shopper-subscriptions) tests with SEPA instead of card.

## Test paying for an existing order on the order page.

1. Ensure the **new checkout experience** (UPE) is enabled.
2. Create a new order in WooCommerce Backend. Set status to pending payment and add a product to the order.
3. Click **Customer payment page ‚Üí**
4. Make payment with each UPE payment method.
5. Order should transition to the processing status. 

## Test UPE form validation for credit card and SEPA

1. As a shopper, add a product to the cart and go to checkout. Confirm UPE element loads.
2. Without entering any payment information, click the Place Order button.
3. Confirm that error messages are displayed for the invalid fields.
4. Refresh the checkout page.
5. Enter a full CC number, but do not enter any expiration or CVV and click Place Order.
6. Confirm that error messages are displayed for the invalid fields and no console errors are shown.
7. Complete all payment fields and click Place Order.
8. Confirm that the order was successfully placed.
9. Repeat the checkout steps with SEPA and an empty/partially filled/then fully field IBAN (`DE89370400440532013000` as an example IBAN).
10. Next as a logged in customer visit the My Account > Payment Methods page.
11. Click Add Payment Method button (ensure saved cards are enabled if it is not present).
12. Run through some of the same tests listed above with empty/partially filled/then fully filled fields on both CC and SEPA and confirm that the proper error messages are displayed and no console errors are shown.
