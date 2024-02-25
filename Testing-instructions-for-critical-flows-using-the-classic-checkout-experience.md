# ⚠️  Deprecated

Superseded by [Critical flows --- Instructions](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Critical-flows-%E2%80%90-Instructions)



---

## Reference

### Shopper

* [Manual plugin installation and setup](#manual-plugin-installation-and-setup)
* [Checkout with normal credit card](#checkout-with-normal-credit-card)
* [Save card at checkout](#save-card-at-checkout)
* [Checkout with saved card](#checkout-with-saved-card)
* [Checkout with SCA card](#checkout-with-sca-card)
* [Checkout failures (with various cards)](#checkout-failures-with-various-cards)
* [Checkout with Payment Request](#checkout-with-payment-request)
* [Add new payment method](#add-new-payment-method)
* [Delete payment method](#delete-payment-method)

### Merchant

* [Manual capture](#manual-capture)
* [Full refund](#full-refund)
* [Partial refund](#partial-refund)
* [Refund failure](#refund-failure)


### Shopper (subscriptions)

* [Purchase subscription product](#purchase-subscription-product)
* [Purchaser free trial subscription](#purchase-free-trial-subscription)
* [Purchase multiple subscriptions (same schedule)](#purchase-multiple-subscriptions-same-schedule)
* [Purchase multiple subscriptions (differing schedules)](#purchase-multiple-subscriptions-differing-schedules)
* [Renew subscription](#renew-subscription)
* [Change payment method to new card](#change-payment-method-to-new-card)
* [Change payment method to saved card](#change-payment-method-to-saved-card)
* [Set default payment method](#set-default-payment-method)
* [Change default payment method](#change-default-payment-method)

### Merchant (subscriptions)

* [Renew subscription automatically](#renew-subscription-automatically)
* [Renew subscription manually](#renew-subscription-manually)

### Blocks: Merchant

* [Blocks: Create a Cart page with the Cart Block](#blocks-create-a-cart-page-with-the-cart-block)
* [Blocks: Create a Checkout page with the Checkout Block](#blocks-create-a-checkout-page-with-the-checkout-block)

### Blocks: Shopper

* [Blocks: Checkout with normal credit card](#blocks-checkout-with-normal-credit-card)
* [Blocks: Checkout with SCA card](#blocks-checkout-with-sca-card)
* [Blocks: Checkout failures (with various cards)](#blocks-checkout-failures-with-various-cards)
* [Blocks: Checkout with Payment Request](#blocks-checkout-with-payment-request-button)
* [Blocks: Save card at checkout](#blocks-save-card-at-checkout)
* [Blocks: Checkout with saved card](#blocks-checkout-with-saved-card)
* [Blocks: Purchase subscription product](#blocks-purchase-subscription-product)
* [Blocks: Purchase free trial subscription](#blocks-purchase-free-trial-subscription)
* [Blocks: Purchase multiple subscriptions](#blocks-purchase-multiple-subscriptions)

### Alternative Payment Methods (APMs)

* [Checkout with iDEAL](#checkout-with-ideal)
* [Checkout with Sofort](#checkout-with-sofort)
* [Checkout with giropay](#checkout-with-giropay)
* [Checkout with EPS](#checkout-with-eps)
* [Checkout with Bancontact](#checkout-with-bancontact)
* [Checkout with Przelewy24](#checkout-with-przelewy24)
* [Checkout with SEPA](#checkout-with-sepa)
* [Checkout with Multibanco](#checkout-with-multibanco)
* [Checkout with Alipay](#checkout-with-alipay)
* [Checkout with Boleto](#checkout-with-boleto)
* [Checkout with OXXO](#checkout-with-oxxo)


# Shopper

## Manual plugin installation and setup

1. Create a new site, install WooCommerce, and finish the setup wizard using United States address as a store address without selecting Stripe on **Business Details** step.

2. If you don't have one already, [create a Stripe account](https://dashboard.stripe.com/register). You don't have to enter details to verify the account because we only use test data for testing.

3. Follow instructions in the docs (https://woocommerce.com/document/stripe/#section-1) to manually install and set up the Stripe Payment Gateway.


## Checkout with normal credit card

1. Make sure WooCommerce is installed and configured on the site and site has at least one simple product.
1. Go to the store page, add a product to the cart and proceed to checkout.
1. Fill in form details and checkout using one of the test cards (e.g. 4242 4242 4242 4242). Do not save card details.
1. Order should be submitted successfully.

## Save card at checkout

1. Make sure WooCommerce is installed and configured on the site and site has at least one simple product.
1. Go to the store page, add a product to the cart and proceed to checkout.
1. Fill in form details and checkout using one of the test cards (e.g. 4242 4242 4242 4242). Check Save payment information checkbox.

<img width="350" alt="image" src="https://user-images.githubusercontent.com/13835680/125148823-7d2b6400-e124-11eb-8c86-9204a441806f.png">

4. Order should be submitted successfully.

## Checkout with saved card

1. Save card information in the store using testing instructions above.
1. Go to the store page, add a product to the cart and proceed to checkout.
1. Select the previously saved card from the list and place the order.
1. Order should be submitted successfully.

## Checkout with SCA card

Follow the steps for checkout with normal card (above) but use one of the SCA cards: https://stripe.com/docs/testing#regulatory-cards. When placing the order an additional modal should be displayed to confirm card authorization.

## Checkout failures (with various cards)

> **Note:** The error messages shown in the Block-based and Shortcode-based checkout experiences are different. GlobalStep caught this issue during a testing cycle, and the bug was reported https://github.com/woocommerce/woocommerce-gateway-stripe/issues/1633. The following error messages may not be correct until that issue has been fixed.
>
> Please continue to ensure that the card numbers listed here produce an error, even though the error message may not be correct.

Follow the steps for checkout with a normal card but using the following test cards:

| Card number      | Expected error message                       | Reason             |
|------------------|----------------------------------------------|--------------------|
| 4000000000000002 | The card was declined.                       | declined           |
| 4000000000009995 | The card was declined.                       | insufficient funds |
| 4000000000009987 | The card was declined.                       | declined (lost)    |
| 4000000000000069 | The card has expired.                        | expired            |
| 4000000000000127 | The card's security code is incorrect.       | CVC incorrect      |
| 4000000000000119 | An error occurred while processing the card. | processing error   |
| 4242424242424241 | The card number is invalid.                  | invalid number     |

## Checkout with Payment Request

This table will guide you on how to load payment request buttons for specific payment options such as Google Pay, Apple Pay, or Link.

|Browser + Wallet|Payment Button|
|:----|:----|
|Safari + Apple Pay enabled|Apple Pay|
|Chrome + Link authenticated|Link|
|Chrome + Google Pay enabled and Link not authenticated|Google Pay|
|Chrome on iOS 16 + Apple Pay and Google Pay enabled|Apple Pay|
|Any browser + No active Apple Pay or Google Pay|Link|

**Testing instructions:**

1. Enable **Express checkouts** in the **WooCommerce > Settings > Payments > Stripe** page and save settings.

<img width="695" alt="image" src="https://user-images.githubusercontent.com/10233985/143887640-b79a5091-29e7-4928-bc83-31eaf3780304.png">


2. Ensure that the store is accessible via public HTTPS URL (e.g. with Jurassic Ninja).
3. Add a credit card to [Chrome Payment settings](chrome://settings/payments). It can be a Stripe test card: 4242 4242 4242 4242, any cardholder name, valid expiration date and any CVV will work.

> **Note:** "Payment Request" option ( Apple Pay, Google Pay, etc. ) will be disabled for subscriptions with free trial if the product isn't virtual or downloadable. This is a limitation of checkout flow and not an issue.

### Checkout from Product Page

1. Go to product page and select product options (quantity and other params if required by product).
2. Click Pay now button.
3. Pick saved card from Chrome payment UI.
4. Order should be completed successfully.

### Checkout from the Cart

1. Add several products to cart and go the cart page.
2. Adjust cart settings if needed.
3. Click Pay now button.
4. Pick saved card from Chrome payment UI.
5. Order should be completed successfully.

### Checkout with 3DS card

1. Set-up Payment Request as described above.
2. Add a 3DS test card like 4000002500003155 to [Chrome Payment settings](chrome://settings/payments). Any cardholder name, valid expiration date and any CVV will work.
3. Try to pay with that card using the Payment Request button.
4. Order should be completed successfully.


## Add new payment method

1. As a Shopper navigate to 'My account -> Payment methods' and click 'Add payment method' button.
2. Observe the following form:

<img width="633" alt="image" src="https://user-images.githubusercontent.com/13835680/125149763-5b34e000-e12a-11eb-8103-aeba4895a595.png">

3. Fill the form in with card number `4242424242424242`, expiration date in future, and any CVC code.
4. Click 'Add payment method' button.
5. Observe 'Payment method successfully added.' success message.
6. Observe the payment method listed:

![](![SuZZsx2JMH.png](https://github.com/woocommerce/woocommerce-gateway-stripe/assets/235523/f4cdc494-a79c-4d70-a895-28c8c0cbb85f))

## Delete payment method

1. After a payment method being added in 'Add new payment method', note the 'Delete' button located on the right side of the payment method entry.
2. Click the 'Delete' button.
3. Observe 'Payment method deleted.' success message.
4. Observe the payment method is not listed anymore:

![](![1ZfoqvNcFF.png](https://github.com/woocommerce/woocommerce-gateway-stripe/assets/235523/eff611dd-a268-4685-a60f-232b7073dc8e))

# Merchant

## Manual capture

> **Note:** It's important that [webhooks are set up correctly](https://woocommerce.com/document/stripe/#webhooks) for the manual capture to work correctly.

1. Using a Merchant account, enable **capture later** in the **WooCommerce > Settings > Payments > Stripe** page and save settings.

<img width="650" alt="image" src="https://user-images.githubusercontent.com/10233985/143888924-84dbae24-82ea-481f-b54d-7def0b78f1d6.png">

2. Follow normal card checkout flow as a Shopper to make a purchase. Take a note of the order number created.
3. Using Merchant account go to the **WooCommerce > Orders** page and open the order created above. The order should have the status `On Hold`.
4. Go to your [Stripe's account dashboard](https://dashboard.stripe.com)
5. Make sure **Viewing test data** is enabled and navigate to the **Payments** page.

<img width="266" alt="image" src="https://user-images.githubusercontent.com/13835680/125149041-0a22ed00-e126-11eb-840d-1a859f1adb0a.png">

6. Locate the payment for the order you just made

<img width="1352" alt="image" src="https://user-images.githubusercontent.com/13835680/125149120-96351480-e126-11eb-9e5c-d2c5fd48f59e.png">

7. Open the order details, click the **Capture** button, and capture the full amount.

<img width="1363" alt="image" src="https://user-images.githubusercontent.com/13835680/125149173-f330ca80-e126-11eb-9127-e8b193ebe585.png">

8. Go back to the order detail screens in your WooCommerce store and observe that the payment should now be captured (the order notes will say **Stripe charge complete (Charge ID: ch_abc...)**), and the order status should be set to **Processing**.


## Full refund

1. Go to the order page for an order purchased with the Stripe Payment Gateway. You might need to create one using steps from the [normal card checkout flow](https://github.com/Automattic/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-normal-credit-card).
2. Click the `Refund` button to activate the refund UI.
3. Update `Qty` and `Refund amount` fields to make sure all products and fees are refunded.
4. Click the `Refund via Stripe` button to issue refund.
5. After page reload check order status (`Refunded`) and notes in the right sidebar. Successful refund notes should be added.
6. Go to your [Stripe's account dashboard](https://dashboard.stripe.com).
7. Make sure **Viewing test data** is enabled and navigate to the **Payments** page.

<img width="266" alt="image" src="https://user-images.githubusercontent.com/13835680/125149041-0a22ed00-e126-11eb-840d-1a859f1adb0a.png">

8. Locate the payment for the order you just made.

<img width="1352" alt="image" src="https://user-images.githubusercontent.com/13835680/125149120-96351480-e126-11eb-9e5c-d2c5fd48f59e.png">

9. Check transaction summary, timeline, and payment details. It should reflect status `Refunded` and refunded amounts.

<img width="489" alt="image" src="https://user-images.githubusercontent.com/13835680/125149474-c1206800-e128-11eb-9e0c-50ade98f6989.png">

## Partial refund

1. Go to the order page for an order purchased with the Stripe Payment Gateway. You might need to create one using steps from the [normal card checkout flow](https://github.com/Automattic/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows#checkout-with-normal-credit-card).
2. Click `Refund` button to activate refund UI.
3. Update `Qty` and `Refund amount` fields to make sure only part (not all) products and fees are refunded.
4. Click `Refund via Stripe` button to issue refund.
5. After page reload check order status (`Processing`) and notes in the right sidebar. Successful refund notes should be added.
6. Go to your [Stripe's account dashboard](https://dashboard.stripe.com).
7. Make sure **Viewing test data** is enabled and navigate to the **Payments** page.

<img width="266" alt="image" src="https://user-images.githubusercontent.com/13835680/125149041-0a22ed00-e126-11eb-840d-1a859f1adb0a.png">

8. Locate the payment for the order you just made.

<img width="1352" alt="image" src="https://user-images.githubusercontent.com/13835680/125149120-96351480-e126-11eb-9e5c-d2c5fd48f59e.png">

9. Check transaction summary, timeline, and payment details. It should reflect status `Partial refund` and refunded amounts.

<img width="489" alt="image" src="https://user-images.githubusercontent.com/13835680/125149540-1eb4b480-e129-11eb-8370-cda33519174b.png">

10. Repeat steps 2-9. Make sure following partial refunds work well and reflected in your [Stripe's account dashboard](https://dashboard.stripe.com).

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

![](![_iOarYXPcF.png](https://github.com/woocommerce/woocommerce-gateway-stripe/assets/235523/b411d4f2-ba16-4836-b59f-83f40a7611b7)).

5. Ensure 'Subscription' link and 'View' button are opening.

## Purchase free trial subscription

1. As a Merchant create a subscription product (see [official documentation](https://woocommerce.com/document/subscriptions/) for more details).
2. Modify the subscription: set 'Free trial' to e.g. 14 days, click 'Update' button in the top-right block on the product edit page.
3. As a Shopper add the product to the cart and start the checkout.
4. Ensure the total is '$0.00' and the product price includes e.g. ' with a 14-day free trial'.
5. Ensure the order items have 'Recurring totals' section with correct subscription price.
6. Complete the checkout and navigate to 'My account -> Subscriptions'.
7. Ensure the new subscription is listed.

> **Note:** "Payment Request" option ( Apple Pay, Google Pay, etc. ) will be disabled for subscriptions with free trial if the product isn't virtual or downloadable. This is a limitation of checkout flow and not an issue.

## Purchase multiple subscriptions (same schedule)

1. As a Merchant create 2 subscription products (see [official documentation](https://woocommerce.com/document/subscriptions/) for more details).
2. The subscription products should use an identical schedule, e.g. both daily, both weekly, both monthly, etc. 
3. As a Shopper add both products to the cart and complete checkout.
4. Navigate to 'My account -> Subscriptions'.
5. Ensure the listing contains only one new entry, click the 'View' button on the right side of the entry.
6. Ensure 'Subscription totals' section lists the subscription products with the correct price.

## Purchase multiple subscriptions (differing schedules)

1. As a Merchant create 2 subscription products (see [official documentation](https://woocommerce.com/document/subscriptions/) for more details).
2. The subscription products should use differing schedules, e.g. one weekly and one monthly. 
3. As a Shopper add both products to the cart and complete checkout.
4. Navigate to 'My account -> Subscriptions'.
5. Ensure the listing contains two new entries, click the 'View' button on the right side of each entry.
6. Ensure 'Subscription totals' section lists the subscription product with the correct price.

## Renew subscription

1. Follow steps from 'Purchase subscription product'.
2. As a Shopper, navigate to 'My account -> My Subscription'.
3. Note the newly created subscription and click the 'View' button located on the right side of the corresponding list entry.
4. Note the content of the 'Related orders' section (after renewing a new entry expected to be listed there).
4. Note the 'Renew now' button and click it.
5. You expected to land on the checkout page.
6. Ensure the 'Complete checkout to renew now.' success message is shown up.
7. Complete the checkout and ensure the 'Related orders' section in the subscription has a new entry.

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

# Blocks: Merchant

## Blocks: Create a Cart page with the Cart Block

1. As a merchant, navigate to **Pages > Add new**.
2. Add the Cart block to the page.
3. Make sure the Cart block is rendered without any errors.

<img width="450" alt="image" src="https://user-images.githubusercontent.com/13835680/125325969-10d18000-e331-11eb-8647-45c4cb6f6e5d.png">

4. Save the page.
5. Go to the store page and add a product to your cart.
6. Go to the newly created Cart page.
7. Make sure the newly created Cart page is loaded without any errors.

<img width="450" alt="image" src="https://user-images.githubusercontent.com/13835680/125326502-a5d47900-e331-11eb-8ecd-7a24c5891e43.png">

## Blocks: Create a Checkout page with the Checkout Block

1. As a merchant, navigate to **Pages > Add new**.
2. Add the Checkout block to the page.
3. Make sure the Checkout block is rendered without any errors.

<img width="450" alt="image" src="https://user-images.githubusercontent.com/13835680/125326039-247ce680-e331-11eb-8c0f-bf03c1d598cf.png">

4. Save the page.
5. Go to the store page and add a product to your cart.
6. Go to the newly created Checkout page.
7. Make sure the newly created Checkout page is loaded without any errors.

<img width="450" alt="image" src="https://user-images.githubusercontent.com/13835680/125326400-889faa80-e331-11eb-85b4-3f0e78268a4b.png">

# Blocks: Shopper

## Blocks: Checkout with normal credit card

1. Add products to the cart.
2. Open a test page with the 'Checkout' block.
3. Provide details necessary for the checkout to complete.
4. Using '4242424242424242' for the card, a future date, and a CVC code, complete checkout.
5. Ensure you are landed on to order overview page.

## Blocks: Checkout with SCA card

1. Add products to the cart.
2. Open a test page with 'Checkout' block.
3. Provide details necessary for the checkout to complete.
4. Using '4000002760003184' for the card, a future date, and a CVC code, complete checkout.
5. Ensure the 3D Secure verification dialog has shown and complete the authentication.
6. Ensure you are landed on to order overview page.

## Blocks: Checkout failures (with various cards)

1. Add products to the cart.
2. Open a test page with 'Checkout' block.
3. Provide details necessary for the checkout to complete.
4. Using card numbers from '[Checkout failures (with various cards)](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#checkout-failures-with-various-cards)', a future date, and a CVC code, try to complete the checkout.
5. Ensure you are getting the 'Something went wrong. Please contact us to get assistance.' error mesage.

## Blocks: Checkout with Payment Request button

1. Set-up Payment Request [as described above](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Testing-instructions-for-critical-flows-using-the-classic-checkout-experience#user-content-checkout-with-payment-request).
2. Add several products to cart and go the page with Cart block.
3. Adjust cart settings if needed.
4. Click Pay now button.
5. Pick saved card from Chrome payment UI.
6. Order should be completed successfully.

## Blocks: Save card at checkout

1. Add products to the cart.
2. Open a test page with 'Checkout' block.
3. Fill in form details and checkout using the non-3DS test card `4242424242424242`. Check the **Save payment information to my account for future purchases** checkbox.

<img width="493" alt="image" src="https://user-images.githubusercontent.com/13835680/125323391-40cb5400-e32e-11eb-9409-9d0cb823c58f.png">

4. Order should be submitted successfully.

Repeat the instructions, but use a 3DS test card instead: `4000002500003155`.

## Blocks: Checkout with saved card

1. Save card information in the store using testing instructions above.
1. Go to the store page, add a product to the cart and proceed to checkout.
1. Open a test page with 'Checkout' block.
1. Select the previously saved non-3DS card from the list and place the order.
1. Order should be submitted successfully.

Repeat the instructions, but use the saved 3DS test card instead.

## Blocks: Purchase subscription product

> **Note:** The WooCommerce Subscriptions plugin did not support the Block-based checkout until v3.1.0, so you need to have WooCommerce Subscriptions v3.1.0 or newer installed on your store.

Repeat the instructions in [Purchase subscription product](#purchase-subscription-product) but on a cart page using the **Cart** block and a Checkout page using the **Checkout** block.

## Blocks: Purchase free trial subscription

> **Note:** The WooCommerce Subscriptions plugin did not support the Block-based checkout until v3.1.0, so you need to have WooCommerce Subscriptions v3.1.0 or newer installed on your store.

Repeat the instructions in [Purchase free trial subscription](#purchase-free-trial-subscription) but on a cart page using the **Cart** block and a Checkout page using the **Checkout** block.

## Blocks: Purchase multiple subscriptions

> **Note:** The WooCommerce Subscriptions plugin did not support the Block-based checkout until v3.1.0, so you need to have WooCommerce Subscriptions v3.1.0 or newer installed on your store.

Repeat the instructions in [Purchase multiple subscriptions](#purchase-multiple-subscriptions) but on a cart page using the **Cart** block and a Checkout page using the **Checkout** block.

# Alternative Payment Methods (APMs)

## Checkout with iDEAL

> **Note:** iDEAL is not supported with WooCommerce Blocks. You must use a checkout page with the `[woocommerce_checkout]` shortcode.

1. Go to **WooCommerce > Settings > General**.
2. Select **Euro (€)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe iDeal – iDeal**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Go to the store page, add a product to the cart and proceed to checkout.
8. Select **iDeal** and click **Place order**.
9. You'll be brought to Stripe's **iDEAL test payment page**. Click **Authorize test payment** to continue.
10. You'll be brought to the store's **Order received** page. Note the **Order number**.
11. Go to **WooCommerce > Orders**.
12. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

## Checkout with Sofort

> **Note:** Sofort is not supported with WooCommerce Blocks. You must use a checkout page with the `[woocommerce_checkout]` shortcode.

> **Note:** You'll need an address in Germany to pay via Sofort. You can generate a fake address that will work [here](https://www.fakeaddressgenerator.com/World/Germany_address_generator).

> **Note:** It's important that [webhooks are set up correctly](https://woocommerce.com/document/stripe/#webhooks) for Sofort payments to work correctly.

1. Go to **WooCommerce > Settings > General**.
2. Select **Euro (€)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe SOFORT – SOFORT**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Go to the store page, add a product to the cart and proceed to checkout.
8. Enter the address you generated [here](https://www.fakeaddressgenerator.com/World/Germany_address_generator) as the billing details.
9. Select **SOFORT** and click **Place order**.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/13835680/128439940-1ee95600-9ca6-4883-8a76-a949df1d5bea.png">

10. You'll be brought to Stripe's **Sofort test payment page**. Click **Authorize test payment** to continue.
11. You'll be brought to the store's **Order received** page. Note the **Order number**.
12. Go to **WooCommerce > Orders**.
13. Find the order you just created (see order number from step 11) and make sure the status is set to **On Hold**.
14. Wait 3 minutes.
15. Reload the WooCommerce > Orders page.
16. Find the order you just created (see order number from step 11) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.



## Checkout with giropay

> **Note:** giropay is not supported with WooCommerce Blocks. You must use a checkout page with the `[woocommerce_checkout]` shortcode.

1. Go to **WooCommerce > Settings > General**.
2. Select **Euro (€)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe Giropay – Giropay**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Go to the store page, add a product to the cart and proceed to checkout.
8. Select **Giropay** and click **Place order**.
9. You'll be brought to Stripe's **giropay test payment page**. Click **Authorize test payment** to continue.
10. You'll be brought to the store's **Order received** page. Note the **Order number**.
11. Go to **WooCommerce > Orders**.
12. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

## Checkout with EPS

> **Note:** EPS is not supported with WooCommerce Blocks. You must use a checkout page with the `[woocommerce_checkout]` shortcode.

1. Go to **WooCommerce > Settings > General**.
2. Select **Euro (€)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe EPS – EPS**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Go to the store page, add a product to the cart and proceed to checkout.
8. Select **EPS** and click **Place order**.
9. You'll be brought to Stripe's **EPS test payment page**. Click **Authorize test payment** to continue.
10. You'll be brought to the store's **Order received** page. Note the **Order number**.
11. Go to **WooCommerce > Orders**.
12. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

## Checkout with Bancontact

> **Note:** Bancontact is not supported with WooCommerce Blocks. You must use a checkout page with the `[woocommerce_checkout]` shortcode.

1. Go to **WooCommerce > Settings > General**.
2. Select **Euro (€)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe Bancontact – Bancontact**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Go to the store page, add a product to the cart and proceed to checkout.
8. Select **Bancontact** and click **Place order**.
9. You'll be brought to Stripe's **Bancontact test payment page**. Click **Authorize test payment** to continue.
10. You'll be brought to the store's **Order received** page. Note the **Order number**.
11. Go to **WooCommerce > Orders**.
12. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

## Checkout with Przelewy24

> **Note:** Przelewy24 is not supported with WooCommerce Blocks. You must use a checkout page with the `[woocommerce_checkout]` shortcode.

1. Go to **WooCommerce > Settings > General**.
2. Select **Euro (€)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe P24 – Przelewy24 (P24)**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Go to the store page, add a product to the cart and proceed to checkout.
8. Select **Przelewy24 (P24)** and click **Place order**.
9. You'll be brought to Stripe's **Przelewy24 test payment page**. Click **Authorize test payment** to continue.
10. You'll be brought to the store's **Order received** page. Note the **Order number**.
11. Go to **WooCommerce > Orders**.
12. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

## Checkout with SEPA

> **Note:** SEPA payments are not supported with WooCommerce Blocks. You must use a checkout page with the `[woocommerce_checkout]` shortcode.

> **Note:** It's important that [webhooks are set up correctly](https://woocommerce.com/document/stripe/#webhooks) for SEPA payments to work correctly.

1. Go to **WooCommerce > Settings > General**.
2. Select **Euro (€)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe SEPA Direct Debit – SEPA Direct Debit**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Go to the store page, add a product to the cart and proceed to checkout.
8. Select **SEPA Direct Debit**.
9. Enter `DE08370400440532013003` as the IBAN Number and click **Place order**.
10. You'll be brought to the store's **Order received** page. Note the **Order number**.
11. Go to **WooCommerce > Orders**.
12. Find the order you just created (see order number from step 10) and make sure the status is set to **On hold**.
13. Wait 3 minutes.
14. Reload the **WooCommerce > Orders** page.
15. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

## Checkout with Multibanco

> **Note:** Multibanco payments are not supported with WooCommerce Blocks. You must use a checkout page with the `[woocommerce_checkout]` shortcode.

> **Note:** It's important that [webhooks are set up correctly](https://woocommerce.com/document/stripe/#webhooks) for Multibanco payments to work correctly.

1. Go to **WooCommerce > Settings > General**.
2. Select **Euro (€)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe Multibanco – Multibanco**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Go to the store page, add a product to the cart and proceed to checkout.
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

## Checkout with Alipay

> **Note:** Alipay is not supported with WooCommerce Blocks. You must use a checkout page with the `[woocommerce_checkout]` shortcode.

1. Go to **WooCommerce > Settings > Payments > Stripe Alipay – Alipay**.
2. Toggle the **Enable/Disable** checkbox to on.
3. Click **Save changes**.
4. Go to the store page, add a product to the cart and proceed to checkout.
5. Select **Alipay** and click **Place order**.
6. You'll be brought to Stripe's **Alipay test payment page**. Click **Authorize test payment** to continue.
7. You'll be brought to the store's **Order received** page. Note the **Order number**.
8. Go to **WooCommerce > Orders**.
9. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

## Checkout with Boleto

> **Note:** Boleto is not supported with WooCommerce Blocks. You must use a checkout page with the `[woocommerce_checkout]` shortcode.

> **Note:** You'll need to set Brazil as your country in the [Stripe account](https://dashboard.stripe.com/settings/account). If it's not possible you'll need to create a new account and set Brazil and use the account for this test.

> **Note:** It's important that [webhooks are set up correctly](https://woocommerce.com/document/stripe/#webhooks) for Boleto payments to work correctly.

1. Go to **WooCommerce > Settings > General**.
2. Select **Brazilian real (R$)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe Boleto – Boleto**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Go to the store page, add a product to the cart (> R$5.00) and proceed to checkout.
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

## Checkout with OXXO

> **Note:** OXXO is not supported with WooCommerce Blocks. You must use a checkout page with the `[woocommerce_checkout]` shortcode.

> **Note:** You'll need to set Mexico as your country in the [Stripe account](https://dashboard.stripe.com/settings/account). If it's not possible you'll need to create a new account and set Mexico and use the account for this test.

> **Note:** It's important that [webhooks are set up correctly](https://woocommerce.com/document/stripe/#webhooks) for OXXO payments to work correctly.

1. Go to **WooCommerce > Settings > General**.
2. Select **Mexican peso ($)** in the **Currency** drop-down.
3. Click **Save changes**.
4. Go to **WooCommerce > Settings > Payments > Stripe OXXO – OXXO**.
5. Toggle the **Enable/Disable** checkbox to on.
6. Click **Save changes**.
7. Go to the store page, add a product to the cart (> $10.00) and proceed to checkout.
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