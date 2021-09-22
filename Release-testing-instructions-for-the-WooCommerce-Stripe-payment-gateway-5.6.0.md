# How to test the Universal Payment Element (UPE)

## Test activating UPE enables the correct payment methods.

1. Go to **WooCommerce -> Settings -> Payments**
1. Note which Stripe payment gateways are enabled.
1. Click **Manage** next to the main Stripe Gateway.
2. Check **Try the new payment experience**.
3. Click **Save Changes** at bottom of the page.
4. When page reloads check that the enabled payments methods at the bottom of the page match the same stripe payment gateways which were enabled before UPE was enabled, except Multibanco and Allipay which are not supported by UPE.
5. Toggle a few payment methods.
6. Disable UPE be un-checking **Try the new payment experience**.
7. View which gateways are enabled on the main **WooCommerce -> Settings -> Payments** page. They should match what was enabled in the UPE settings.

## Test Checking out with UPE
1. Go to **WooCommerce -> Settings -> Payments -> Stripe**
2. Check **Try the new payment experience**.
3. Click **Save Changes** at bottom of the page.
5. Enable all payment methods. Card, SEPA, Bancontact, Sofort, Giropay, EPS, iDeal, P24.
4. Add product to cart and go to checkout.
5. Select Card. Enter test CC #.
6. Repeat for each payment method.

## Test Checking out with Saved Payment method. 

## Test adding a new Saved Payment method on the account page.

## Test paying for an existing order on the order page.

## Test UPE element reasonable matches current theme

## Test UPE works with subscriptions




