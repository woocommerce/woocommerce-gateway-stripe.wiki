# Shared tests

**Test the flows under [Critical flows ‐ Instructions](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions) having the Updated checkout experience enabled.**

## Enable the **Updated checkout experience** (UPE)

1. Go to the **Stripe extension settings page > Settings tab**, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=settings`.
2. Scroll down to "Advanced settings"
3. Check the checkbox labeled "Enable the updated checkout experience" and save
<img width="700" alt="Toggling UPE" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/137d71c3-4081-4656-8fec-f9cc02b65c22">

# Specific tests for the Updated checkout experience (UPE)

## Test the checkout PE reasonably matches the current theme

Install and activate several WordPress themes and check for both the block and shortcode checkouts:
* CSS rules are read from the theme and passed to the PE iFrame on the checkout page.
* The selected payment method in the PE should have the same color as the place order button.
* The text inputs in the UPE element should have the same background and border colors as the rest of the inputs on the page.

## Test activating PE enables the correct payment methods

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
