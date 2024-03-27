# Shared tests

**Test the flows under [Critical flows ‐ Instructions](/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions) having the Updated checkout experience enabled.**

# Specific tests for the Updated checkout experience (UPE)

## Test SEPA Subscriptions

1. Ensure the **updated checkout experience** (PE) is enabled.
2. Ensure SEPA Direct Debit is enabled.
3. Follow the instructions in [checkout with SEPA](/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-‐-Instructions#checkout-with-sepa-direct-debit-payment) to be able to listen to webhooks and accept SEPA orders.
4. Repeat the [Shopper (subscriptions)](/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-‐-Instructions#shopper-subscriptions-1) tests with SEPA instead of card.
5. Repeat the [Merchant (subscriptions)](/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-‐-Instructions#shopper-subscriptions-1) tests with SEPA instead of card.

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
