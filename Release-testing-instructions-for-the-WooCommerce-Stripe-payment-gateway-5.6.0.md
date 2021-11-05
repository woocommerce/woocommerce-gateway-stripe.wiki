# How to test the new payment experience - Universal Payment Element (UPE)

### Background

The new payment experience, also known as Universal Payment Element (UPE) provides a new checkout experience, supporting multiple local payment methods in the same UI component. Please read "UPE element" as the new UI checkout component, and "UPE payment methods" as the payment methods supported under this new checkout component.

<img width="310" alt="UPE checkout" src="https://user-images.githubusercontent.com/5509901/134406066-5914af22-b1e5-4024-822c-4ddfd83547f7.png">

## Test activating UPE enables the correct payment methods.

1. Go to **WooCommerce -> Settings -> Payments**
1. Note which Stripe payment gateways are enabled.
1. Click **Manage** next to the main Stripe Gateway.
2. Check **Try the new payment experience**.
3. Click **Save Changes** at bottom of the page.
4. When page reloads check that the enabled payments methods at the bottom of the page match the same stripe payment gateways which were enabled before UPE was enabled, except Multibanco and Alipay which are not supported by UPE.
5. Toggle a few payment methods.
6. Disable UPE by un-checking **Try the new payment experience**.
7. Click **Save Changes** at bottom of the page.
8. View which gateways are enabled on the main **WooCommerce -> Settings -> Payments** page. They should match what was enabled in the UPE settings.

<!-- We should request a re-run of the critical flows whenever possible, so we don't need to duplicate testing instructions

## Test Checking out with UPE
1. Go to **WooCommerce -> Settings -> Payments -> Stripe**
2. Check **Try the new payment experience**.
3. Click **Save Changes** at bottom of the page.
5. Enable all payment methods. Card, SEPA, Bancontact, SOFORT, Giropay, EPS, iDeal, P24.
4. Add product to cart and go to checkout.
5. Select Card. Enter test CC #.
6. Repeat for each payment method.

## Test Checking out with Saved Payment method. 
1. Go to **WooCommerce -> Settings -> Payments -> Stripe**
2. Check **Try the new payment experience**.
6. Check **Enable Payment via Saved Cards**.
3. Click **Save Changes** at bottom of the page.
5. Enable payment methods which support saving for use later: Card, SEPA, Bancontact, Sofort, iDeal
9. Add Product to cart and checkout with Card. Check **Save payment information to my account for future purchases.**
10. Add a product to card again and checkout choosing saved payment method.
11. Repeat for SEPA, Bancontact, Sofort and iDeal.

## Test adding a new Saved Payment method on the account page.
1. Go to **WooCommerce -> Settings -> Payments -> Stripe**
2. Check **Try the new payment experience**.
6. Check **Enable Payment via Saved Cards**.
3. Click **Save Changes** at bottom of the page.
4. Login with customer account.
3. Go to **My Account -> Payment Methods**, click on **Add Payment Method**. 
4. Add a Credit card with a test CC #.
5. Click **Make default** on the new payment method.
6. Attempt to checkout with the new method.
7. It should work
8. Repeat for SEPA, Bancontact, Sofort and iDeal.

-->

## Test UPE element reasonably matches current theme

Install and activate several WordPress themes and check:
* CSS rules are read from the theme and passed to the UPE iFrame on the checkout page.
* The selected payment method in the UPE should have the same color as the place order button.
* The text inputs in the UPE element should have the same background and border colors as the rest of the inputs on the page.

## Critical flows with UPE

* Ensure **Try the new payment experience** (UPE) is enabled.
* Please re-run the critical flows below. Note these are slightly different from the [critical flows](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience) page and there are more tests at the bottom.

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

* [Manual capture](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#manual-capture) - Note: With manual capture enabled, "card" will be the only UPE method available regardless of what is chosen in the admin. While this is counter-intuitive and may seem like a bug, it is expected behavior for _this_ release.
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

Note: Make sure to enable the payment methods below under the "New payment experience" setting.

* [Checkout with iDEAL](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-ideal)
* [Checkout with Sofort](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-sofort)
* [Checkout with Giropay](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-giropay)
* [Checkout with EPS](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-eps)
* [Checkout with Bancontact](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-bancontact)
* [Checkout with Przelewy24](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-przelewy24)
* [Checkout with SEPA](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-sepa)

## Test SEPA Subscriptions

1. Ensure **Try the new payment experience** (UPE) is enabled.
2. Ensure SEPA Direct Debit is enabled.
3. Follow the instructions in [checkout with SEPA](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-with-sepa) to be able to listen to webhooks and accept SEPA orders.
4. Repeat the [Shopper (subscriptions)](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#shopper-subscriptions) tests with SEPA instead of card.
5. Repeat the [Merchant (subscriptions)](/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#shopper-subscriptions) tests with SEPA instead of card.

## Test paying for an existing order on the order page.

1. Ensure **Try the new payment experience** (UPE) is enabled.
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

## Exploratory testing with UPE enabled

Please perform some exploratory testing around the checkout flows and **WooCommerce > Payments > Stripe** settings with UPE enabled and let us know if you find any errors or inconsistencies.

