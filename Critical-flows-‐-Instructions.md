# Table of Contents

### Setup

* [Manual plugin installation and setup](#manual-plugin-installation-and-setup)
* [Express Checkout setup](#express-checkout-setup)
* [Webhooks setup](#webhooks-setup)
* [Enable the Optimized Checkout Suite](#enable-the-optimized-checkout-suite)
* [Enable Adaptive Pricing](#enable-adaptive-pricing)
* [Create the Cart and Checkout block pages](#create-the-cart-and-checkout-block-pages)

<!-- TODOs:
* For subscriptions flows - Install WooCommerce subscriptions -->

### Shopper

* [Checkout with normal credit card](#checkout-with-normal-credit-card)
* [Save card at checkout](#save-card-at-checkout)
* [Checkout with saved card](#checkout-with-saved-card)
* [Checkout failures (with various cards)](#checkout-failures-with-various-cards)
* [Checkout with SCA card](#checkout-with-sca-card)
* [Checkout failure with SCA card](#checkout-failure-with-sca-card)
* [Checkout with Express Checkout](#checkout-with-express-checkout)
* [Checkout with Optimized Checkout](#checkout-with-optimized-checkout)
* [Save and reuse a payment method with Optimized Checkout](#save-and-reuse-a-payment-method-with-optimized-checkout)
* [Checkout with Adaptive Pricing](#checkout-with-adaptive-pricing)
* [Add a new payment method](#add-a-new-payment-method)
* [Delete a saved payment method](#delete-a-saved-payment-method)
* [Checkout via the Pay for Order page](#checkout-via-the-pay-for-order-page)
* [Cards - Checkout form validation](#cards-checkout-form-validation)
* [Cards - Add Payment Method form validation](#cards-add-payment-method-form-validation)

<!--
TODOs:
* Save a SCA card at checkout
* Checkout with saved SCA card
* Add a new SCA card
* Payment Request on the checkout page -->

### Merchant

* [Manual capture](#manual-capture)
* [Full refund](#full-refund)
* [Partial refund](#partial-refund)
* [Refund failure](#refund-failure)

### Shopper (subscriptions)

* [Purchase subscription product](#purchase-subscription-product)
* [Purchase free trial subscription](#purchase-free-trial-subscription)
* [Purchase multiple subscriptions (same schedule)](#purchase-multiple-subscriptions-same-schedule)
* [Purchase multiple subscriptions (differing schedules)](#purchase-multiple-subscriptions-differing-schedules)
* [Renew subscription](#renew-subscription)
* [Change payment method to new card](#change-payment-method-to-new-card)
* [Change payment method to saved card](#change-payment-method-to-saved-card)
* [Set default payment method](#set-default-payment-method)
* [Change default payment method](#change-default-payment-method)
* [Purchase subscriptions using SEPA](#purchase-subscriptions-using-sepa)

### Merchant (subscriptions)

* [Renew subscription automatically](#renew-subscription-automatically)
* [Renew subscription manually](#renew-subscription-manually)

### Alternative Payment Methods (APMs)

* [Checkout with iDEAL](#checkout-with-ideal)
* [~Checkout with Sofort~](#checkout-with-sofort)
* [~Checkout with giropay~](#checkout-with-giropay)
* [Checkout with EPS](#checkout-with-eps)
* [Checkout with Bancontact](#checkout-with-bancontact)
* [Checkout with Przelewy24](#checkout-with-przelewy24)
* [Checkout with SEPA (Direct debit payment)](#checkout-with-sepa-direct-debit-payment)
* [SEPA - Checkout form validation](#sepa-checkout-form-validation)
* [SEPA - Add Payment Method form validation](#sepa-add-payment-method-form-validation)
* [Checkout with Multibanco](#checkout-with-multibanco)
* [Checkout with Alipay](#checkout-with-alipay)
* [Checkout with Boleto](#checkout-with-boleto)
* [Checkout with OXXO](#checkout-with-oxxo)
* [Checkout with Klarna](#checkout-with-klarna)
* [Checkout with Affirm](#checkout-with-affirm)
* [Checkout with ACH Direct Debit](#checkout-with-ach-direct-debit)
* [Checkout with Pre-Authorized Debit (ACSS)](#checkout-with-pre-authorized-debit-acss)
* [Checkout with BECS Direct Debit](#checkout-with-becs-direct-debit)
* [Checkout with BLIK](#checkout-with-blik)
* [Other payment methods](#other-payment-methods)
* [Checkout with Link](#checkout-with-link)

# Setup

## Manual plugin installation and setup

1. Create a new site, install WooCommerce, and finish the setup wizard using United States address as a store address without selecting Stripe on **Business Details** step.
1. If you don't have one already, [create a Stripe account](https://woo.com/document/stripe/setup-and-configuration/connecting-to-stripe/#create-account). You don't have to enter details to verify the account because we only use test data for testing.
1. Follow the instructions in the docs [Connecting to a Stripe account](https://woo.com/document/stripe/setup-and-configuration/connecting-to-stripe/) to manually install and set up the Stripe Payment Gateway.
    - Click on the **Create or connect a test account** button.

<p align="center">
<img width="500" alt="Screenshot 2024-08-02 at 5 40 38 PM" src="https://github.com/user-attachments/assets/40095495-eb44-4487-bb71-ea39854a86bf">
</p>

* Select or create an account.
* Go through the Stripe onboarding steps. At the end, you should be automatically redirected back to the store.
* Once you're back on the site, click the **Configure connection** button.
* On the **Test** tab, confirm your account is connected. 

<p align="center">
<img width="500" alt="Screenshot 2024-08-02 at 5 43 14 PM" src="https://github.com/user-attachments/assets/84ae6145-f387-45d4-a9fb-2f5fb4ada2b9">
</p>


1. Import test products to your store. [Instructions](https://woo.com/document/importing-woocommerce-sample-data/#section-2). [CSV with sample products to import](https://github.com/woocommerce/woocommerce/blob/trunk/plugins/woocommerce/sample-data/sample_products.csv).
1. Create a page with the Classic Checkout block on it.
    - Go to **Pages > Add New**.
    - Under the available blocks, select the "Classic Checkout" one.
    - Publish the page.

    <img width="600" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/5961f5b4-d7e4-4d4f-a38c-818893b60f1e">

1. Create a page with the Classic cart block on it.
    - Go to **Pages > Add New**.
    - Under the available blocks, select the "Classic Cart" one.
    - Publish the page.

## Create the Cart and Checkout block pages

The shortcode pages above cover the classic flows. Most flows also have a Blocks column, so create the block versions too:

1. Go to **Pages > Add New**, insert the **Cart** block, and publish the page.
2. Go to **Pages > Add New**, insert the **Checkout** block, and publish the page.
3. Under **WooCommerce > Settings > Advanced > Page setup**, switch the Cart and Checkout pages between the shortcode and block versions depending on the column you are testing.

## Express Checkout setup

<a id="payment-request-setup" />

1. As a merchant, go to **Stripe settings > Payment Methods tab > Express checkouts**, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods`.
     <img width="600" alt="Express checkouts settings" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/ec5f2b7e-1d17-421a-b742-f9bd176d6115">
1. Enable Apple Pay / Google Pay.
1. Enable Link too.
1. Go to the Express Checkout customization options, under **Express checkouts > Apple Pay / Google Pay > Customize** at `siteurl/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods&area=payment_requests`.
1. Under **Show express checkouts on**, enable all options: Checkout, Product page, and Cart.
1. Ensure that the store is accessible via public HTTPS URL (e.g. with Jurassic Ninja).
1. Add a credit card to [Chrome Payment settings](chrome://settings/payments). It can be a Stripe test card: 4242 4242 4242 4242, any cardholder name, valid expiration date and any CVV will work.

## Webhooks setup

In version 8.6.0 Webhooks are now automatically configured when you onboarded. If you need to reconfigure your webhooks you can follow this guide.

1. Go to **WooCommerce → Settings → Payments → Stripe**
2. Go to the settings tab.
3. Click the **Configure connection** button.
4. Click the **Reconfigure webhooks** button to automatically set up your webhooks.

| <img width="1080" alt="Screenshot 2024-08-02 at 5 54 18 PM" src="https://github.com/user-attachments/assets/b012e200-0372-4370-93d3-51110286b905"> | <img width="627" alt="Screenshot 2024-08-02 at 5 54 36 PM" src="https://github.com/user-attachments/assets/534aa94b-b7d4-4114-8b1d-9ab17f89b012"> |
|--------|--------|




## Enable the Optimized Checkout Suite

The Optimized Checkout Suite (OC) renders every Stripe payment method inside one Stripe Payment Element and, since 11.0.0, follows your Stripe Payment Method Configuration through Dynamic Payment Methods. It is **on by default** for new installs (since 10.7.0) and for eligible existing stores (since 10.8.0), so check its state before testing either mode:

1. Go to the Stripe extension settings page > Settings tab, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=settings`.
2. Scroll down to **Advanced settings**.
3. Check or uncheck **Enable Optimized Checkout Suite (recommended)** and save.

Payment method rows on the Payment Methods tab still control what is offered when OC is disabled. When OC is enabled, the methods come from the Payment Method Configuration in your Stripe Dashboard.

## Enable Adaptive Pricing

Adaptive Pricing lets shoppers pay in their local currency through a Stripe Checkout Session. It requires the Optimized Checkout Suite, automatic capture (manual capture must be off), working webhooks, and a Stripe account based in a supported country. It is on by default for eligible stores since 10.8.0.

1. Enable the Optimized Checkout Suite as above.
2. In the same **Advanced settings** area, enable **Adaptive Pricing** and save. If the toggle is disabled, the message next to it names the blocking requirement.
3. Test mode skips Stripe's eligibility checks, so a test-mode store can be used. To see a converted currency, shop from a VPN location with a different currency, or use the simulated-shopper approach in `tests/e2e/tests/checkout/adaptive-pricing.spec.js`.

See the [v10.6.0 release testing instructions](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/v10.6.0-%E2%80%90-Release-testing-instructions) for the full Adaptive Pricing walkthrough.

# Shopper

## Checkout with normal credit card

1. Add a product to the cart and proceed to checkout.
1. Fill in form details and checkout using one of the test cards (e.g. 4242 4242 4242 4242).
1. Do not save card details.
1. Place the order.
1. Confirm the order is submitted successfully.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |
| Optimized Checkout  | ✔                   | ✔                       |

## Save card at checkout

1. Log in to the store as a shopper.
1. Add a product to the cart and proceed to checkout.
1. Fill in form details and checkout using one of the test cards (e.g. 4242 4242 4242 4242).
1. Check the "Save payment information" checkbox.

    | Block checkout | Classic checkout |
    |----------------|------------------|
    | <img width="350" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/a9664460-e375-4a1b-9577-cbc01e4eee4f"> | <img width="350" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/27325b43-e444-4e84-bbfe-6dfbb1ce061c"> |

1. Place the order.
1. Confirm the order is submitted successfully.
1. Confirm the card was saved in the store. It must be listed under **My account > Payment methods**.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with saved card

1. Save a card in the store. Follow the testing instructions under [Save card at checkout](#save-card-at-checkout) if in doubt.
1. Add a product to the cart and proceed to checkout.
1. Select the previously saved card from the list and place the order.
1. Confirm the order is submitted successfully.


**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout failures (with various cards)

Follow the steps from [Checkout with normal credit card](#checkout-with-normal-credit-card) but using the following test cards:

| Card number      | Expected error message                       | Reason             |
|------------------|----------------------------------------------|--------------------|
| 4000000000000002 | The card was declined.                       | declined           |
| 4000000000009995 | The card was declined.                       | insufficient funds |
| 4000000000009987 | The card was declined.                       | declined (lost)    |
| 4000000000000069 | The card has expired.                        | expired            |
| 4000000000000127 | The card's security code is incorrect.       | CVC incorrect      |
| 4000000000000119 | An error occurred while processing the card. | processing error   |
| 4242424242424241 | The card number is invalid.                  | invalid number     |

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with SCA card

1. Add a product to the cart and proceed to checkout.
1. Use one of the [SCA test cards](https://stripe.com/docs/testing#regulatory-cards) (e.g. 4000002760003184).
1. Place the order.
1. Confirm that the 3D Secure verification dialog is displayed.
1. Click on "Complete" to complete the authorization.
1. Confirm the order is submitted successfully.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout failure with SCA card

1. Add a product to the cart and proceed to checkout.
1. Use the SCA failing card with the number 4000008260003178.
1. Place the order.
1. On the 3D Secure verification dialog that's displayed, click on "Complete" to complete the authorization.
1. Confirm an error message saying "Your card has insufficient funds." is displayed.
1. Use a SCA successful card, like 4000002500003155.
1. Place the order.
1. On the 3D Secure verification dialog that's displayed, click on "Fail" to mimick a failed authorization.
1. Confirm that an error message saying "We are unable to authenticate your payment method. Please choose a different payment method and try again." is displayed.
1. Place the order again.
1. On the 3D Secure verification dialog, click on "Complete".
1. Confirm the order is submitted successfully.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with Express Checkout

<p id="checkout-with-payment-request"><em>Prior to 10.0, Payment Request buttons were also supported.</em></p>

This table will guide you on how to load Express Checkout buttons for specific payment options such as Google Pay, Apple Pay, or Link.


|Provider| Browser | Other requirements |
|:----|:----|:----|
|Apple Pay| Safari | Apple Wallet is set up on device|
|Google Pay| any modern browser | - |
|Link| any modern browser | - |


> **Notes:** Express Checkout buttons ( Apple Pay, Google Pay, Link ) will be disabled for subscriptions with free trial if the product isn't virtual or downloadable. This is a limitation of checkout flow and not an issue.

### Checkout from Product Page

1. Go to product page and select product options (quantity and other params if required by product).
2. Click Pay now button.
3. Pick saved card from Chrome payment UI.
4. Order should be completed successfully.

| Stripe's experience | Single product page |
|---------------------|---------------------|
| Current             | ✔                   |

### Checkout from the Cart

1. Add several products to cart and go the cart page.
2. Adjust cart settings if needed.
3. Click Pay now button.
4. Pick saved card from Chrome payment UI.
5. Order should be completed successfully.

**This flow applies to:**

| Stripe's experience | WC's block cart | WC's shortcode cart |
|---------------------|-----------------|---------------------|
| Current             | ✔               | ✔                   |

### Checkout with 3DS card

1. Set up Payment Express Checkout as described above.
2. Add a 3DS test card like 4000002500003155 to [Chrome Payment settings](chrome://settings/payments). Any cardholder name, valid expiration date and any CVV will work.
3. Try to pay with that card using the Express Checkout button.
4. Order should be completed successfully.

## Checkout with Optimized Checkout

> **Note:** [Optimized Checkout must be enabled](#enable-the-optimized-checkout-suite) for this flow. Optimized Checkout shows the title **Payment Options** on the classic checkout and **Payment Methods** on the Blocks checkout.

1. Add a product to the cart and proceed to checkout.
2. The Stripe box should be a single Payment Element listing the methods from your Stripe Payment Method Configuration.
3. Select **Card**, enter `4242 4242 4242 4242`, any future expiry date, and any CVC, then click **Place order**.
4. You'll be brought to the store's **Order received** page. Note the **Order number**.
5. Go to **WooCommerce > Orders** and make sure the order status is **Processing** (or **Completed** for digital products).
6. Repeat with a 3DS card (`4000 0027 6000 3184`). The authentication modal should open on the page and the order should complete after you approve it.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Save and reuse a payment method with Optimized Checkout

1. Log in as a customer and check out with Optimized Checkout as above, ticking the **Save payment information** checkbox before placing the order. When Link handles save consent, the checkbox is replaced by Link's own prompt inside the element.
2. Go to **My Account > Payment methods** and confirm the card is listed.
3. Start a new checkout. The saved card should be offered above the Payment Element; select it and place the order.
4. Go to **WooCommerce > Orders** and make sure the order status is **Processing** (or **Completed** for digital products).

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with Adaptive Pricing

> **Note:** [Adaptive Pricing must be enabled](#enable-adaptive-pricing) for this flow.

1. As a shopper whose currency differs from the store currency, add a product to the cart and proceed to checkout.
2. A currency selector should appear in the payment box, showing the converted amount in the shopper's currency.
3. Enter a test card and click **Place order**.
4. The **Order received** page and the order confirmation email should show the converted amount and, for EEA shoppers, the ECB rate notice.
5. Go to **WooCommerce > Orders**, open the order, and confirm the **Paid by customer** row shows the converted amount and currency.
6. Repeat as a shopper in the store's own currency. The checkout should still go through the Checkout Session path and complete without a currency selector.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Add a new payment method

1. As a shopper, navigate to **My account > Payment methods**
1. Click on the "Add payment method" button.
1. Fill the form in with card number `4242424242424242`, expiration date in future, and any CVC code.
    <img width="600" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/9f49858e-a5be-489a-9aea-f1ffac778f98">
1. Click on the "Add payment method" button.
1. Confirm a "Payment method successfully added" success message is displayed.
1. Confirm the payment method you just added is listed under **My account > Payment methods**
    <img width="600" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/5e34667e-9885-4b6d-ab06-86ea8a67c7b3">

**This flow applies to:**

| Stripe's experience | Payment methods page |
|---------------------|----------------------|
| Current             | ✔                    |

## Delete a saved payment method

1. Follow the steps under [Add a new payment method](#add-a-new-payment-method) if none is already saved.
1. Go to **My account > Payment methods**.
1. Locate the payment method you just added. Click on its "Delete" button.
1. Confirm a "Payment method deleted" success message is displayed.
1. Confirm the payment method is not listed anymore.
    <img width="600" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/452abf38-fecf-4bdd-9d56-2d28728a7382">

**This flow applies to:**

| Stripe's experience | Payment methods page |
|---------------------|----------------------|
| Current             | ✔                    |

## Checkout via the Pay for Order page

Repeat this flow using the following payment methods to check out:
- Debit/credit card
- [SEPA](#checkout-with-sepa-direct-debit-payment)

1. As a merchant, go to the create a new order page at `siteurl/wp-admin/admin.php?page=wc-orders&action=new`
1. Set the order status to `Pending payment` and add a product to the order.
1. On the sidebar at the right, click on "Create".
1. On the edit order page, click on "Customer payment page →".
1. Place the order.
1. Confirm that the order status gets updated to "Processing".

**This flow applies to:**

| Stripe's experience | Pay for Order page   |
|---------------------|----------------------|
| Current             | ✔                    |

## Cards - Checkout form validation

1. Add a product to the cart and proceed to checkout.
1. Confirm that an error message is displayed and no console errors are shown when clicking on the "Place order" button for the following scenarios:
    - Don't add any payment information.
    - Enter a full CC number (e.g. 4242 4242 4242 4242), but don't enter any expiration or CVV number.
    - Enter a partial CC number

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |


## Cards - Add Payment Method form validation

1. Log in as a shopper.
1. Go to the My Account > Payment Methods page > Add Payment Method button.
1. Select Cards as the payment method to be added.
1. Confirm that an error message is displayed and no console errors are shown when clicking on the "Add payment method" button for the following scenarios:
    - Don't add any payment information.
    - Enter a full CC number (e.g. 4242 4242 4242 4242), but don't enter any expiration or CVV number.
    - Enter a partial CC number

| Stripe's experience | Add Payment Method page |
|---------------------|-------------------------|
| Current             | ✔                       |

# Merchant

## Manual capture

> **Note:** [Webhooks must be set up](#webhooks-setup) for this flow.

1. As a Merchant, go to **WooCommerce > Settings > Payments > Stripe > Settings tab > Payments & transactions**.
1. Check off the checkbox for **Issue an authorization on checkout, and capture later** to enable capture later.

<img width="650" alt="image" src="https://user-images.githubusercontent.com/10233985/143888924-84dbae24-82ea-481f-b54d-7def0b78f1d6.png">

1. Save the settings.
1. Follow normal card checkout flow as a Shopper to make a purchase. Take a note of the order number created.
1. Using Merchant account go to the **WooCommerce > Orders** page and open the order created above. The order should have the status `On Hold`.
1. Go to your [Stripe's account dashboard](https://dashboard.stripe.com)
1. Make sure **Viewing test data** is enabled and navigate to the **Payments** page.

<img width="266" alt="image" src="https://user-images.githubusercontent.com/13835680/125149041-0a22ed00-e126-11eb-840d-1a859f1adb0a.png">

16. Locate the payment for the order you just made.

<img width="1352" alt="image" src="https://user-images.githubusercontent.com/13835680/125149120-96351480-e126-11eb-9e5c-d2c5fd48f59e.png">

1. Open the order details, click the **Capture** button, and capture the full amount.

<img width="1363" alt="image" src="https://user-images.githubusercontent.com/13835680/125149173-f330ca80-e126-11eb-9127-e8b193ebe585.png">

18. Go back to the order detail screens in your WooCommerce store and observe that the payment should now be captured (the order notes will say **Stripe charge complete (Charge ID: ch_abc...)**), and the order status should be set to **Processing**.


## Full refund

1. Go to the order page for an order purchased with the Stripe Payment Gateway. You might need to create one using steps from the [normal card checkout flow](https://github.com/Automattic/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-normal-credit-card).
1. Click the `Refund` button to activate the refund UI.
1. Update `Qty` and `Refund amount` fields to make sure all products and fees are refunded.
1. Click the `Refund via Stripe` button to issue refund.
1. After page reload check order status (`Refunded`) and notes in the right sidebar. Successful refund notes should be added.
1. Go to your [Stripe's account dashboard](https://dashboard.stripe.com).
1. Locate the payment for the order you just made.

<img width="1352" alt="image" src="https://user-images.githubusercontent.com/13835680/125149120-96351480-e126-11eb-9e5c-d2c5fd48f59e.png">

1. Check transaction summary, timeline, and payment details. It should reflect status `Refunded` and refunded amounts.

<img width="489" alt="image" src="https://user-images.githubusercontent.com/13835680/125149474-c1206800-e128-11eb-9e0c-50ade98f6989.png">

## Partial refund

1. Go to the order page for an order purchased with the Stripe Payment Gateway. You might need to create one using steps from the [normal card checkout flow](https://github.com/Automattic/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-normal-credit-card).
1. Click `Refund` button to activate refund UI.
1. Update `Qty` and `Refund amount` fields to make sure only part (not all) products and fees are refunded.
1. Click `Refund via Stripe` button to issue refund.
1. After page reload check order status (`Processing`) and notes in the right sidebar. Successful refund notes should be added.
1. Go to your [Stripe's account dashboard](https://dashboard.stripe.com).
1. Locate the payment for the order you just made.

<img width="1352" alt="image" src="https://user-images.githubusercontent.com/13835680/125149120-96351480-e126-11eb-9e5c-d2c5fd48f59e.png">

1. Check transaction summary, timeline, and payment details. It should reflect status `Partial refund` and refunded amounts.

<img width="489" alt="image" src="https://user-images.githubusercontent.com/13835680/125149540-1eb4b480-e129-11eb-8370-cda33519174b.png">

1. Repeat steps 2-9. Make sure following partial refunds work well and reflected in your [Stripe's account dashboard](https://dashboard.stripe.com).

## Refund failure

1. As a Shopper make a purchase using test card 4000000000005126 and make a note of order number.
2. As a Merchant go to the order page for the created order.
3. Click `Refund` button to activate refund UI.
4. Update `Qty` and `Refund amount` fields to make sure all or part of the products and fees are refunded.
5. Click `Refund via Stripe` button to issue refund.
6. After page reload check order status (`Refunded`) and notes in the right sidebar. **Successful refund notes should be added**.
7. Reload the order page, check that refund failure notes added to the order.
8. Go to your [Stripe's account dashboard](https://dashboard.stripe.com).
9. Make sure **Viewing test data** is enabled and navigate to the **Payments** page.
10. Locate the payment for the order you just made.
11. Observe that the transaction has the `Succeeded` status, but the timeline shows the refund failure.

<img width="489" alt="image" src="https://user-images.githubusercontent.com/13835680/125149738-36406d00-e12a-11eb-9f0b-e7dca6386645.png">

# Shopper (subscriptions)

## Purchase subscription product

1. As a Merchant create a subscription product (see [official documentation](https://woocommerce.com/document/subscriptions/) for more details).
2. As a Shopper purchase the product using a test card.
3. Navigate to 'My account -> My Subscription'.
4. Ensure the new subscription is listed there:

![](https://github.com/woocommerce/woocommerce-gateway-stripe/assets/235523/b411d4f2-ba16-4836-b59f-83f40a7611b7)

5. Ensure 'Subscription' link and 'View' button are opening.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Purchase free trial subscription

1. As a Merchant create a subscription product (see [official documentation](https://woocommerce.com/document/subscriptions/) for more details).
2. Modify the subscription: set 'Free trial' to e.g. 14 days, click 'Update' button in the top-right block on the product edit page.
3. As a Shopper add the product to the cart and start the checkout.
4. Ensure the total is '$0.00' and the product price includes e.g. ' with a 14-day free trial'.
5. Ensure the order items have 'Recurring totals' section with correct subscription price.
6. Complete the checkout and navigate to 'My account -> Subscriptions'.
7. Ensure the new subscription is listed.

> **Note:** "Payment Request" option ( Apple Pay, Google Pay, etc. ) will be disabled for subscriptions with free trial if the product isn't virtual or downloadable. This is a limitation of checkout flow and not an issue.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Purchase multiple subscriptions (same schedule)

1. As a Merchant create 2 subscription products (see [official documentation](https://woocommerce.com/document/subscriptions/) for more details).
2. The subscription products should use an identical schedule, e.g. both daily, both weekly, both monthly, etc.
3. As a Shopper add both products to the cart and complete checkout.
4. Navigate to 'My account -> Subscriptions'.
5. Ensure the listing contains only one new entry, click the 'View' button on the right side of the entry.
6. Ensure 'Subscription totals' section lists the subscription products with the correct price.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Purchase multiple subscriptions (differing schedules)

1. As a Merchant create 2 subscription products (see [official documentation](https://woocommerce.com/document/subscriptions/) for more details).
2. The subscription products should use differing schedules, e.g. one weekly and one monthly.
3. As a Shopper add both products to the cart and complete checkout.
4. Navigate to 'My account -> Subscriptions'.
5. Ensure the listing contains two new entries, click the 'View' button on the right side of each entry.
6. Ensure 'Subscription totals' section lists the subscription product with the correct price.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Renew subscription

1. Follow steps from 'Purchase subscription product'.
2. As a Shopper, navigate to 'My account -> My Subscription'.
3. Note the newly created subscription and click the 'View' button located on the right side of the corresponding list entry.
4. Note the content of the 'Related orders' section (after renewing a new entry expected to be listed there).
4. Note the 'Renew now' button and click it.
5. You expected to land on the checkout page.
6. Ensure the 'Complete checkout to renew now.' success message is shown up.
7. Complete the checkout and ensure the 'Related orders' section in the subscription has a new entry.

**This flow applies to:**

| Stripe's experience | Subscription renewal |
|---------------------|----------------------|
| Current             | ✔                    |

## Change payment method to new card

1. Follow steps from 'Purchase subscription product'.
2. As a Shopper, navigate to 'My account -> Subscriptions' and open the newly created subscription entry.
3. Observe a 'Change payment' button for 'Actions'. Click the 'Change payment' button.
4. In the second block, select 'Use a new payment method' option.
5. Provide 4242424242424242 as the test card number, future expiration date, and a CVC code.
6. Click 'Change payment method' button.
7. Observe the 'Payment method updated.' success message.
8. Ensure the 'Payment' line in the very first block is reflecting the card data you have provided.

## Change payment method to saved card

1. Follow steps from 'Add new payment method'.
2. Follow steps from 'Purchase subscription product'.
3. As a Shopper, navigate to 'My account -> Subscriptions' and open the newly created subscription entry.
4. Observe a 'Change payment' button in 'Actions'.
5. Click 'Change payment' button.
6. In the second block, select the method created at the first step.
7. Click 'Change payment method' button.
8. Observe the 'Payment method updated.' success message.
9. Ensure the 'Payment' line in the very first block is reflecting the card data you have provided.

## Set default payment method

Follow steps from 'Change payment method to saved card', except:
1. Make 2 purchases of subscription products, so you get 2 entries in the subscription listing.
2. Make sure to mark 'Update the payment method used for all of my current subscriptions (optional)' checkbox when changing the payment method.
3. Ensure both subscription entries are using the selected payment method.

## Change default payment method

After completing steps from 'Set default payment method' change payment method again:
1. Make sure to mark 'Update the payment method used for all of my current subscriptions (optional)' checkbox when changing the payment method.
2. Ensure both subscription entries are using the new payment method.

## Purchase subscriptions using SEPA

1. Follow the instructions in [checkout with SEPA](#checkout-with-sepa-direct-debit-payment) to be able to listen to webhooks and accept SEPA orders.
4. Repeat the [Shopper (subscriptions)](#shopper-subscriptions-1) tests with SEPA instead of card.
5. Repeat the [Merchant (subscriptions)](#merchant-subscriptions-1) tests with SEPA instead of card.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

# Merchant (subscriptions)

## Renew subscription automatically

1. As a Merchant create a subscription product (see [official documentation](https://woocommerce.com/document/subscriptions/) for more details).
2. As a Merchant navigate to 'WooCommerce -> Settings -> Subscriptions'
3. Enable 'Display the auto renewal toggle' and click 'Save changes' button on page bottom.
4. As a Shopper add the subscription product to the cart and complete checkout.
5. As a Shopper, navigate to 'My account -> Subscriptions' and open the newly created subscription entry.
6. Ensure 'Auto renew' toggle is available and enabled.
7. Ensure 'Payment' states the selected payment method.
8. Copy the subscription ID (#) for your newly created subscription.
9. As a Merchant, navigate to 'WooCommerce -> Status -> Scheduled Actions'.
10. As a Merchant, use the subscription ID in the 'Search hook, args and claim ID' field, on the top-right corner of the page.
11. Search for a 'Pending' hook named 'woocommerce_scheduled_subscription_payment' and which argument states `'subscription_id' => {SUBSCRIPTION_ID}`.
12. Hover over the table row and click 'Run' to simulate an automatic renewal for the newly created subscription.
13. As a Shopper, navigate to 'My account -> Subscriptions', and ensure the given subscription is updated and another order entry is attached to it under 'Related orders'.
14. Note the 'Next payment date' should remain the same (i.e. one month ahead).

## Renew subscription manually

1. As a Merchant create a subscription product (see [official documentation](https://woocommerce.com/document/subscriptions/) for more details).
2. As a Merchant navigate to 'WooCommerce -> Settings -> Subscriptions'
3. Enable 'Accept Manual Renewals', ' Turn off Automatic Payments ' and click 'Save changes' button on page bottom.
4. As a Shopper add the subscription product to the cart and complete checkout.
5. As a Shopper, navigate to 'My account -> Subscriptions' and open the newly created subscription entry.
6. Ensure 'Payment' states 'Via Manual Renewal'.
7. Observe a 'Renew now' button displayed for 'Actions'. Click the 'Renew now' button.
8. Ensure you are landed to the checkout page and can complete the checkout.
9. Navigate to 'My account -> Subscriptions -> View Subscription' and ensure the subscription is updated and a new order entry is attached under 'Related orders'.
10. Note the 'Next payment date' should be up-to-date (i.e. two months ahead).

# Alternative Payment Methods (APMs)

## Checkout with iDEAL

1. Go to **WooCommerce > Settings > General**.
2. Select **Euro (€)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > iDEAL**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Add a product to the cart and proceed to checkout.
8. Select **iDEAL** and click **Place order**.
9. You'll be brought to Stripe's **iDEAL test payment page**. Click **Authorize test payment** to continue.
10. You'll be brought to the store's **Order received** page. Note the **Order number**.
11. Go to **WooCommerce > Orders**.
12. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## ~Checkout with Sofort~

> Sofort was [deprecated by Stripe](https://docs.stripe.com/payments/sofort) and is no longer displayed under the available payment methods. Refunds and subscription renewals for existing Sofort orders keep working. Skip this flow.

## ~Checkout with giropay~

> Giropay was removed from the Stripe extension on [8.5.0](https://github.com/woocommerce/woocommerce-gateway-stripe/releases/tag/8.5.0#:~:text=Tweak%20%2D-,Remove%20Giropay,-from%20the%20list). Giropay was [deprecated by Stripe](https://docs.stripe.com/payments/giropay) on June 30, 2024

## Checkout with EPS

1. Go to **WooCommerce > Settings > General**.
2. Select **Euro (€)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > EPS**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Add a product to the cart and proceed to checkout.
8. Select **EPS** and click **Place order**.
9. You'll be brought to Stripe's **EPS test payment page**. Click **Authorize test payment** to continue.
10. You'll be brought to the store's **Order received** page. Note the **Order number**.
11. Go to **WooCommerce > Orders**.
12. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with Bancontact

1. Go to **WooCommerce > Settings > General**.
2. Select **Euro (€)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > Bancontact**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Add a product to the cart and proceed to checkout.
8. Select **Bancontact** and click **Place order**.
9. You'll be brought to Stripe's **Bancontact test payment page**. Click **Authorize test payment** to continue.
10. You'll be brought to the store's **Order received** page. Note the **Order number**.
11. Go to **WooCommerce > Orders**.
12. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with Przelewy24

1. Go to **WooCommerce > Settings > General**.
2. Select **Euro (€)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > Przelewy24**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Add a product to the cart and proceed to checkout.
8. Select **Przelewy24 (P24)** and click **Place order**.
9. You'll be brought to Stripe's **Przelewy24 test payment page**. Click **Authorize test payment** to continue.
10. You'll be brought to the store's **Order received** page. Note the **Order number**.
11. Go to **WooCommerce > Orders**.
12. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with SEPA (Direct debit payment)

> **Note:** [Webhooks must be set up](#webhooks-setup) for this flow.

1. Go to **WooCommerce > Settings > General**.
2. Select **Euro (€)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > Direct debit payment**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Add a product to the cart and proceed to checkout.
8. Select **SEPA Direct Debit**.
9. Enter `DE08370400440532013003` as the IBAN Number and click **Place order**.
10. You'll be brought to the store's **Order received** page. Note the **Order number**.
11. Go to **WooCommerce > Orders**.
12. Find the order you just created (see order number from step 10) and make sure the status is set to **On hold**.
13. Wait 3 minutes.
14. Reload the **WooCommerce > Orders** page.
15. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |


## SEPA - Checkout form validation

1. Add a product to the cart and proceed to checkout.
1. Select SEPA as the payment method to be used.
1. Confirm that an error message is displayed and no console errors are shown when clicking on the "Place order" button for the following scenarios:
    - Don't enter any payment information.
    - Add a partial IBAN number.

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |


## SEPA - Add Payment Method form validation

1. Log in as a shopper.
1. Go to the My Account > Payment Methods page > Add Payment Method button.
1. Select SEPA as the payment method to be added.
1. Confirm that an error message is displayed and no console errors are shown when clicking on the "Add payment method" button for the following scenarios:
    - Don't enter any payment information.
    - Add a partial IBAN number.

| Stripe's experience | Add Payment Method page |
|---------------------|-------------------------|
| Current             | ✔                       |

## Checkout with Multibanco

> **Note:** [Webhooks must be set up](#webhooks-setup) for this flow.

1. Go to **WooCommerce > Settings > General**.
2. Select **Euro (€)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > Multibanco**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Add a product to the cart and proceed to checkout.
8. Select **Multibanco** and click **Place order**.
9. You'll be brought to Stripe's **Multibanco test payment page**. Click **Return to site** to continue.
10. You'll be brought to the store's **Order received** page. Note the **Order number**.
11. Go to **WooCommerce > Orders**.
12. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.
13. Open the order details page for the order you just created.
14. Make sure there are 3 notes associated with the order:
    1. "Awaiting Multibanco payment Order status changed from Pending payment to On hold."
    2. "Order status changed from On hold to Processing."
    3. "Stripe charge complete (Charge ID: py_xxx)"

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✘                   | ✔                       |

## Checkout with Alipay

1. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > Alipay**.
2. Toggle the **Enable/Disable** checkbox to on.
3. Click **Save changes**.
4. Add a product to the cart and proceed to checkout.
5. Select **Alipay** and click **Place order**.
6. You'll be brought to Stripe's **Alipay test payment page**. Click **Authorize test payment** to continue.
7. You'll be brought to the store's **Order received** page. Note the **Order number**.
8. Go to **WooCommerce > Orders**.
9. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with Boleto

> **Note:** [Webhooks must be set up](#webhooks-setup) for this flow.

> **Note:** You'll need to set Brazil as your country in the [Stripe account](https://dashboard.stripe.com/settings/account). If it's not possible you'll need to create a new account and set Brazil and use the account for this test.

1. Go to **WooCommerce > Settings > General**.
2. Select **Brazilian real (R$)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > Boleto**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Add a product to the cart (> R$5.00) and proceed to checkout.
8. Type in a [valid Brazilian address](https://www.fakeaddressgenerator.com/World/Brazil_address_generator).
9. Select **Boleto**, use `81200558022` in the CPF/CNPJ field and click **Place order**.
10. A modal containing a voucher must show up. Close it.
11. You'll be brought to the store's **Order received** page. Note the **Order number**.
12. Go to **WooCommerce > Orders**.
13. Find the order you just created (see order number from step 11) and make sure the status is set to **On hold**.
14. Wait 3 minutes.
15. Reload the WooCommerce > Orders page.
16. Find the order you just created (see order number from step 11) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with OXXO

> **Note:** [Webhooks must be set up](#webhooks-setup) for this flow.

> **Note:** You'll need to set Mexico as your country in the [Stripe account](https://dashboard.stripe.com/settings/account). If it's not possible you'll need to create a new account and set Mexico and use the account for this test.

1. Go to **WooCommerce > Settings > General**.
2. Select **Mexican peso ($)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > OXXO**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Add a product to the cart (> $10.00) and proceed to checkout.
8. Type in a [valid Mexican address](https://www.fakeaddressgenerator.com/All_countries/address1/country/Mexico).
9. Select **OXXO** and click **Place order**.
10. A modal containing a voucher must show up. Close it.
11. You'll be brought to the store's **Order received** page. Note the **Order number**.
12. Go to **WooCommerce > Orders**.
13. Find the order you just created (see order number from step 11) and make sure the status is set to **On hold**.
14. Wait 3 minutes.
15. Reload the WooCommerce > Orders page.
16. Find the order you just created (see order number from step 11) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with Klarna

> **Note:** [Webhooks must be set up](#webhooks-setup) for this flow. Klarna is available for USD stores with a US billing address, among other currency and country pairs.

1. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > Klarna**, enable it, and save.
2. Add a product to the cart and proceed to checkout with a US billing address.
3. Select **Klarna** and click **Place order**.
4. You'll be redirected to Klarna's test flow. Approve the test payment using the credentials from [Stripe's Klarna testing docs](https://docs.stripe.com/payments/klarna/accept-a-payment#test-integration).
5. You'll be brought back to the store's **Order received** page. Note the **Order number**.
6. Go to **WooCommerce > Orders** and make sure the order status is **Processing** (or **Completed** for digital products). The admin New Order and customer Processing emails should be sent once the webhook confirms the payment.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with Affirm

> **Note:** Affirm is available for USD stores with a US billing address, and only for totals above $50.

1. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > Affirm**, enable it, and save.
2. Add products totalling more than $50 to the cart and proceed to checkout with a US billing address.
3. Select **Affirm** and click **Place order**.
4. You'll be redirected (or a popup opens) to Affirm's test flow. Approve the test payment using [Stripe's Affirm testing docs](https://docs.stripe.com/payments/affirm/accept-a-payment#test-integration).
5. You'll be brought back to the store's **Order received** page. Note the **Order number**.
6. Go to **WooCommerce > Orders** and make sure the order status is **Processing** (or **Completed** for digital products).

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with ACH Direct Debit

> **Note:** [Webhooks must be set up](#webhooks-setup) for this flow. ACH is available for USD stores with a US billing address. The payment is asynchronous: the order stays **On hold** until Stripe confirms it.

1. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > ACH Direct Debit**, enable it, and save.
2. Add a product to the cart and proceed to checkout with a US billing address.
3. Select **ACH Direct Debit**. Stripe's Financial Connections modal opens inside the payment box.
4. Click **Agree and continue**, dismiss the Link prompt with **Not now** if it appears, choose the **Success** test account, click the connect button, then **Done**.
5. Click **Place order**.
6. You'll be brought to the store's **Order received** page. Note the **Order number**.
7. Go to **WooCommerce > Orders**. The order should be **On hold**, then move to **Processing** (or **Completed** for digital products) once the `payment_intent.succeeded` webhook arrives. In test mode this takes a few minutes.
8. Repeat while logged in with **Save payment information** ticked, then check out again choosing the saved bank account.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with Pre-Authorized Debit (ACSS)

> **Note:** [Webhooks must be set up](#webhooks-setup) for this flow. ACSS requires a CAD store currency and a Canadian billing address. The payment is asynchronous.

1. Go to **WooCommerce > Settings > General** and select **Canadian dollar (CAD)** as the currency.
2. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > Pre-Authorized Debit**, enable it, and save.
3. Add a product to the cart and proceed to checkout with a Canadian billing address.
4. Select **Pre-Authorized Debit**. A bank authorization notice is shown under the method.
5. Click **Place order**. In the **Link an ACSS Debit account** modal click **Agree**, choose **Simulate successful**, then **Agree** again.
6. You'll be brought to the store's **Order received** page. Note the **Order number**.
7. Go to **WooCommerce > Orders**. The order should be **On hold**, then move to **Processing** (or **Completed** for digital products) once the webhook confirms the payment.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with BECS Direct Debit

> **Note:** [Webhooks must be set up](#webhooks-setup) for this flow. BECS requires an AUD store currency and an Australian billing address. The payment is asynchronous.

1. Go to **WooCommerce > Settings > General** and select **Australian dollar (AUD)** as the currency.
2. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > BECS Direct Debit**, enable it, and save.
3. Add a product to the cart and proceed to checkout with an Australian billing address. BECS should not be offered for a non-Australian address.
4. Select **BECS Direct Debit**, enter BSB `000000` and account number `000123456`, and click **Place order**.
5. You'll be brought to the store's **Order received** page. Note the **Order number**.
6. Go to **WooCommerce > Orders**. The order should be **On hold**, then move to **Processing** (or **Completed** for digital products) once the webhook confirms the payment.

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Checkout with BLIK

> **Note:** BLIK requires a PLN store currency and a Polish billing address.

1. Go to **WooCommerce > Settings > General** and select **Polish złoty (PLN)** as the currency.
2. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > BLIK**, enable it, and save.
3. Add a product to the cart and proceed to checkout with a Polish billing address.
4. Select **BLIK**, enter the 6-digit test code `123456`, and click **Place order**.
5. You'll be brought to the store's **Order received** page. Note the **Order number**.
6. Go to **WooCommerce > Orders** and make sure the order status is **Processing** (or **Completed** for digital products).

**This flow applies to:**

| Stripe's experience | WC's block checkout | WC's shortcode checkout |
|---------------------|---------------------|-------------------------|
| Current             | ✔                   | ✔                       |

## Other payment methods

These methods are supported but don't have a dedicated flow yet. Enable each on the **Payment Methods** tab, set the store currency it requires, and follow Stripe's testing docs for the test-mode approval step:

| Method | Currency / country | Stripe testing docs |
|--------|--------------------|---------------------|
| Afterpay / Clearpay | USD, AUD, CAD, GBP, NZD with a matching billing country | [docs](https://docs.stripe.com/payments/afterpay-clearpay/accept-a-payment#test-integration) |
| Cash App Pay | USD, US billing address | [docs](https://docs.stripe.com/payments/cash-app-pay/accept-a-payment#test-integration) |
| WeChat Pay | Several currencies; shows a QR code at checkout | [docs](https://docs.stripe.com/payments/wechat-pay/accept-a-payment#test-integration) |
| BACS Direct Debit | GBP, UK billing address; asynchronous | [docs](https://docs.stripe.com/payments/bacs-debit/accept-a-payment#test-integration) |
| Amazon Pay | Express checkout button on product, cart, and checkout; needs an Amazon sandbox buyer account | [docs](https://docs.stripe.com/payments/amazon-pay/accept-a-payment#test-integration) |

## Checkout with Link

1. Go to **WooCommerce > Settings > Payments > Stripe > Payment Methods tab > Express checkouts > Link**.
2. Toggle the **Enable/Disable** checkbox to on.
3. Click **Save changes**.
4. Add a product to the cart and proceed to checkout.

### Using a new email address

1. Get a test email from https://10minutemail.com/ or a similar service. This can be skipped if you're fairly certain that your test email has not been registered with Stripe Link yet.
2. Enter your name, billing/shipping details, and test credit card info.
3. After typing the test credit card info, a section asking you to register with Stripe Link should appear.
4. Make sure the checkbox "Save your info for secure 1-click checkout with Link" is checked.
5. The email address field should have been auto-filled with the email address you entered in the checkout form
6. Enter any phone number, e.g. `(800) 555-0175`.
7. Complete the purchase.
8. You'll be brought to the store's **Order received** page. Note the **Order number**.
9. Verify that the Payment Method is "Link".
10. Go to **WooCommerce > Orders**.
11. Find the order you just created (see order number from step 6) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

### Using a Link-registered email address

1. Enter an already-registered Link email address in checkout. You may use the one you used for the "New Email" scenario.
2. In the payment box, choose "Credit / Debit Card". You will either be:
   - already signed in, in which case your saved credit card(s) will be loaded and displayed, -or-
   - asked to authenticate by entering a one-time code. Enter "000000".
3. Use a saved credit card by clicking the button that says "Use <card-brand> ****<last-4-digits>".
4. Complete the purchase.
5. You'll be brought to the store's **Order received** page. Note the **Order number**.
6. Verify that the Payment Method is "Link".
7. Go to **WooCommerce > Orders**.
8. Find the order you just created (see order number from step 6) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.
