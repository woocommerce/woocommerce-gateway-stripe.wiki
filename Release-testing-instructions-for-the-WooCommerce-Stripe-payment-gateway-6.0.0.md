## Make sure loading state on Payment Request Buttons is triggered correctly in the Cart and Checkout blocks

> **Note:** You'll need to be using WooCommerce Blocks version 6.4.0 or newer for this to work.

> **Note:** Both tests require you to use the Cart and Checkout blocks instead of the Shortcode-based checkout pages.

> **Note:** Both tests require you to make sure Payment Request Buttons are displayed on the Cart and Checkout pages.

### Testing the loading state in the Cart Block

1. Add any item(s) to your cart.
2. Go to the **Cart** page.
3. Wait for the Payment Request Button (PRB) to load.
4. Change the amount of any of the items in your cart.
5. Make sure the PRB is greyed out and disabled, and the Payment Request modal isn't opened if you click it while the PRB is greyed out.
6. After the PRB is reenabled click the PRB to open the payment request modal.
7. Cancel the Payment Request.
8. Change the amount of any of the items in your cart again.
9. Make sure the PRB is again greyed out and disabled, and the Payment Request modal isn't opened if you click it while the PRB is greyed out.
10. After the PRB is reenabled click the PRB to open the payment request modal.
11. Make sure you can complete a payment successfully this time.

### Testing the loading state in the Checkout Block

1. Add any item(s) to your cart.
2. Go to the **Checkout** page.
3. Wait for the Payment Request Button (PRB) to load.
4. Change the state in your address.
    - You could also change any other settings that will cause WooCommerce to reevaluate the shipping costs.
5. Make sure the PRB is greyed out and disabled, and the Payment Request modal isn't opened if you click it while the PRB is greyed out.
6. After the PRB is reenabled click the PRB to open the payment request modal.
7. Cancel the Payment Request.
8. Change the state in your address again.
9. Make sure the PRB is again greyed out and disabled, and the Payment Request modal isn't opened if you click it while the PRB is greyed out.
10. After the PRB is reenabled click the PRB to open the payment request modal.
11. Make sure you can complete a payment successfully this time.


## Make sure customers are not required to click on "use new payment method" when no card is saved on Pay Order Page
- As a shopper
- With UPE active
- Remove any saved card in My account > Payment Methods
- Buy any product
- Go to checkout
- Select Stripe as the payment gateway
- Make sure the radio button "Use new payment method" does not show up
- Use a **valid** card `4242 4242 4242 4242`
- Click on save credit card
- Place order
- Must be successful
- Repeat but this time use the saved card to checkout
- The saved card radio button and the "Use new payment method" must show 
- Place order
- Must be successful

- Remove any saved card in My account > Payment Methods
- Buy any product
- Go to checkout
- Select Stripe as the payment gateway
- Make sure the radio button "Use new payment method" does not show up
- Use an **invalid** card `4000000000000002`
- Try to place order
- Go to My account > Orders
- Click on pay on the last order
- Select Stripe
- Make sure the radio button "Use new payment method" does not show up
- Select Stripe as the payment method
- Use a valid card `4242 4242 4242 4242`
- Place the order
- Must be successful
- Repeat but this time use the saved card to checkout on pay order page
- The saved card radio button and the "Use new payment method" must show 
- Place order
- Must be successful

## Make sure payment method names are correctly capitalized
> **Note**: For the following tests, here are the correct payment method name's capitalizations: `iDEAL`, `Sofort`, and `giropay`.

#### Make sure Stripe card's description has payment method names' correctly capitalized

- As a merchant, go to `WooCommerce > Settings > Payments`
- Select the `Stripe` payment method
- If account keys have been entered, make sure to remove them
- Ensure the `Get started with Stripe` card displays the capitalization of the payment methods, iDEAL and Sofort, correctly (see image below)
 
![image](https://user-images.githubusercontent.com/6844516/144537464-72d1212f-2b1e-41d8-8a6a-6640e6672beb.png)

#### Make sure admin notices have payment method names' correctly capitalized
- As a merchant, go to `WooCommerce > Settings > Payments`
- Enable `Stripe giropay`, `Stripe iDEAL`, and `Stripe Sofort`
- Refresh the page
- Ensure the notices at the top of the page displays the capitalization of the payment methods, iDEAL, giropay, and Sofort, correctly (see image below)

![image](https://user-images.githubusercontent.com/6844516/144658883-818d2592-40c9-4c87-a7e2-d28699ef1f0b.png)

#### Make sure admin "Payments" tab's title has payment method's name's correctly captialized

- As a merchant, go to `WooCommerce > Settings > Payments`
- Click on `Stripe giropay` link, to configure
- If account keys have not been entered, make sure to enter them
- Ensure the page's title at the top of the page displays the capitalization of `Stripe giropay` correctly (see image below)
  - Repeat this for `Stripe iDEAL` and `Stripe Sofort`

![image](https://user-images.githubusercontent.com/6844516/144780233-b631819d-6cd5-4fdf-be3c-5e9e111d73c4.png)

#### Make sure Sofort's checkout notice is correctly capitalized at checkout

- As a merchant, go to `WooCommerce > Settings > Payments`
- Enable `Stripe Sofort`
- Click on `Stripe Sofort` link, to configure
- If account keys have not been entered, make sure to enter them
- Go to `WooCommerce > Settings > General`
- Update the `Currency` field to "Euro" and click `Save changes`
- Next, as a customer, add an item to your cart and proceed to checkout
- Enter `Billing details` and select a country that is not supported by Sofort (e.g. France)
- Ensure notice that appears at the top of the page displays the capitalization of Sofort correctly (see image below)

![image](https://user-images.githubusercontent.com/6844516/144868956-7f47dae5-3170-41a5-885b-8dc898f03190.png)

## Make sure the user is redirected to the settings tab after a successful account connection

Follow instructions in the docs (https://woocommerce.com/document/stripe/#section-1) to set up the Stripe Payment Gateway.

1 - On a clean install, go to the Stripe settings page (/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe), and connect an account using OAuth (needs SSL enabled).

Expected result: the page is redirected to the settings tab after the connection. **The `Enable Stripe` checkbox is disabled.**

2 - On a clean install, go to the Stripe settings page (/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe), and connect an account entering the account keys manually.

Expected result: the page is redirected to the settings tab after the connection. **The `Enable Stripe` checkbox is disabled.**

<img width="1152" alt="Screen Shot 2021-12-22 at 14 14 16" src="https://user-images.githubusercontent.com/4153905/147130612-c8c3f1c9-3b5d-4c2f-b89a-acff8574cf8a.png">

## Make sure a message is prompted when navigating out of Stripe settings with unsaved changes

- In the admin area, Go to WooCommerce > Settings > Payments"
- Click the "Manage" button in the Stripe row
- Click any input from the "Payment Methods" tab
- Click the "Settings" tab

Expected Result: No alert should be displayed.

- Click any link from the sidebar

Expected Result: Alert should be displayed.

- Go back to Payment Methods by clicking the "Payment Methods" tab

Expected Result: No alert should be displayed

- Refresh page
- Click the "Settings" tab
- Click any input or enter any tests into to any input text
- Click any link from the sidebar

Expected Result: Alert should be displayed

## Make sure a message is shown when new payment methods are activated in the account

Prepare test keys from a verified and unverified account (2 different accounts). 

Using the keys from the unverified account:

1 - Enable UPE on the settings tab of the plugin settings (/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods).

2 - Enable all payment methods for the Stripe account on [the Stripe dashboard](https://dashboard.stripe.com/settings/payments)

3 - Check if the payment methods appear in the Plugin settings page with the `requires activation` status (screenshot below).

<img width="600" alt="Screen Shot 2021-12-22 at 15 31 42" src="https://user-images.githubusercontent.com/4153905/147139408-ef1946ee-9a1a-4417-bd0a-665c3b67bab7.png">


4 - Use an account already verified to update the keys on the settings tab (**Do it in a new browser tab, do not touch the tab opened in the payment methods list**)

5 - Once the keys were updated on the new tab you used on step 4, click `Refresh payment methods` on the 3-dots menu from the payment methods list. (screenshot below)

<img width="600" alt="Screen Shot 2021-12-22 at 15 32 24" src="https://user-images.githubusercontent.com/4153905/147139411-2d10559b-4ddd-49a2-85a3-792af69b7ae2.png">


6 - You should see a message like in the screenshot below, listing all payment methods that are now active in the Stripe account used for testing.

<img width="600" alt="Screen Shot toast message" src="https://user-images.githubusercontent.com/4153905/145871727-1c166b99-cba2-47df-8ad6-816f61bcf457.png">

## Make sure the account keys modal works as expected and there is no page redirects when the keys are saved.

From [the stripe settings dashboard](http://localhost:8082/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=settings):

1 - Click `Edit account keys`

2 - Check that all input fields don't show autocomplete options. For live and test keys.

3 - Enter valid live keys and save.

Expected Result: 
- Save button is blocked for a while. 
- Modal closes automatically. 
- Message `Account keys Saved` is shown. 
- Page is not reloaded. 

4 - Enter valid test keys and save.

Expected Result: 
- Save button is blocked for a while. 
- Modal closes automatically. 
- Message `Account keys Saved` is shown. 
- Page is not reloaded. 

5 - Enter invalid live keys and save.

Expected Result: 
- Save button is blocked for a while. 
- Modal **does not close** automatically. 
- Message `Error saving account keys.` is shown. 
- Page is not reloaded. 

6 - Enter invalid test keys and save.

Expected Result: 
- Save button is blocked for a while. 
- Modal **does not close** automatically. 
- Message `Error saving account keys.` is shown. 
- Page is not reloaded. 