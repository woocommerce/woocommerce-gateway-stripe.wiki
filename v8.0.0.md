## Settings interface - disabled New Checkout Experience (or UPE)

1. Go to the **Stripe extension settings page > Settings tab**, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=settings`.
2. Scroll down to "Advanced settings"
3. Uncheck the checkbox labeled "Enable the updated checkout experience" and save
<img width="700" alt="Toggling UPE" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/137d71c3-4081-4656-8fec-f9cc02b65c22">

**Assertions**
1. Go to the Payment methods tab, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods`
2. Scroll down to the "Payment methods" section
3. Confirm that:
    - All of the Payment methods are displayed, except for Alipay and Bancontact
    - There's a "Change display order" button in the card header
    - There's a "Customize" button after each of the payment methods
    - Next to the "Payment methods" title, there's no pill with the string "Early access"
    - Next to the "Change display order" button, there are no three dots for an expandable menu
<img width="700" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/a98349cf-4322-411d-be86-98b2545f7eeb">

## Settings interface - enabled New Checkout Experience (or UPE)
1. Go to the **Stripe extension settings page > Settings tab**, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=settings`.
2. Scroll down to "Advanced settings"
3. Check the checkbox labeled "Enable the updated checkout experience" and save
<img width="700" alt="Toggling UPE" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/137d71c3-4081-4656-8fec-f9cc02b65c22">

**Assertions**
1. Go to the Payment methods tab, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods`
2. Scroll down to the "Payment methods" section
3. Confirm that:
    - All of the Payment methods are displayed, except for OXXO, Boleto, Alipay, and Bancontact
    - Next to the "Payment methods" title, there's a pill with the string "Early access"
    - Next to the "Change display order" button, there are three dots
    - Clicking on the three dots from the previous point displays an expandable menu. The options are "Refresh payment methods" and "Disable"
    - In the card header, there's no "Change display order" button
    - After each of the payment methods, there's no "Customize" button
<img width="700" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/989ecc65-396e-4978-98cf-ac7f8e520473">

## Currency requirements for payment methods - enabled New Checkout Experience (or UPE)
1. Set your store currency to EUR. Under **WooCommerce > Settings > General > Currency** `siteurl/wp-admin/admin.php?page=wc-settings&tab=general`
2. Enable the New Checkout Experience, under **Stripe extension settings page > Settings tab > Advanced settings**, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=settings`
3. Go to the Payment Methods tab, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods`
4. Enable all of the available payment methods

**Assertions**

1. Go to the Payment Methods tab, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods`
2. Confirm that:
    - All Payment Methods can be enabled, except for OXXO and Boleto
    - OXXO and Boleto have a yellow icon where the checkbox should be
    - Hovering over the yellow icon displays a message about the currency requirements
    <img width="700" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/89cd6c35-9bd8-4068-bd7a-a9688d26d85c">

3. Set your store currency to USD. Under **WooCommerce > Settings > General > Currency** `siteurl/wp-admin/admin.php?page=wc-settings&tab=general`
4. Confirm that:
    - Only "Credit cards / debit cards" can be enabled
    - The rest of the payment methods display the currency requirement for EUR, except for OXXO and Boleto
    - On the checkout page, only "Credit cards / debit cards" is displayed in the available payment methods
    <img width="700" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/278cb98f-0c9f-487b-bdd3-b940559401e8">

## Currency requirements for payment methods - disabled New Checkout Experience (or UPE)
1. Set your store currency to EUR. Under **WooCommerce > Settings > General > Currency** `siteurl/wp-admin/admin.php?page=wc-settings&tab=general`
2. Disable the New Checkout Experience, under **Stripe extension settings page > Settings tab > Advanced settings**, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=settings`
3. Go to the Payment Methods tab, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods`
4. Enable all of the available payment methods

**Assertions**

1. Go to the Payment Methods tab, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods`
2. Confirm that:
    - All Payment Methods can be enabled, except for OXXO and Boleto
    - OXXO and Boleto have a yellow icon where the checkbox should be
    - Hovering over the yellow icon displays a message about the currency requirements
3. Set your store currency to USD. Under **WooCommerce > Settings > General > Currency** `siteurl/wp-admin/admin.php?page=wc-settings&tab=general`
4. Confirm that:
    - Only "Credit cards / debit cards" can be enabled
    - The rest of the payment methods display the currency requirement for EUR, except for OXXO and Boleto
    - On the checkout page, only "Credit cards / debit cards" is displayed in the available payment methods

## Display the Account activation requirements

1. Connect your store to a Stripe test account. [Instructions here](https://woo.com/document/stripe/setup-and-configuration/connecting-to-stripe/)
2. Go to the Payment Methods tab, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods`
3. Confirm that:
    - There's a notice saying "Payment methods require activation in your Stripe dashboard" at the top of the Payment Methods card
    - Clicking on the "Activate Stripe account" button takes you to `https://dashboard.stripe.com/settings/payments`
<img width="700" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/8db0b13f-0fd7-41d2-941c-f2fa7095b9ab">

**If you have a confirmed account**
1. Connect your store to this confirmed Stripe account. [Instructions here](https://woo.com/document/stripe/setup-and-configuration/connecting-to-stripe/)
2. Go to the Payment Methods tab, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods`
3. Confirm there's no notice saying "Payment methods require activation in your Stripe dashboard" at the top of the Payment Methods card


## Changing the display order of payment methods
1. Go to the **Stripe extension settings page > Settings tab**, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=settings`.
2. Scroll down to "Advanced settings"
3. Uncheck the checkbox labeled "Enable the updated checkout experience" and save
4. Set your store currency to EUR. Under **WooCommerce > Settings > General > Currency** `siteurl/wp-admin/admin.php?page=wc-settings&tab=general`
5. Go to the Payment Methods tab, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods`
6. Enable all of the available payment methods that can be enabled and save

**Assertions**
1. Click on the "Change display order" button, located in the title section of the "Payment methods" card
2. Change the display order of the payment methods, and click on "Save display order"
3. Go to the shortcode/classic checkout page
4. Confirm that the payment methods are displayed in the defined order
5. Go to the block checkout page
6. Confirm that the payment methods are displayed in the defined order
7. On the Settings page, change the display order of the payment methods
8. Click on "Cancel"
9. Confirm that the order of the payment methods is the same as it was before you changed it

## Customizing the payment methods properties
1. Go to the **Stripe extension settings page > Settings tab**, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=settings`.
2. Scroll down to "Advanced settings"
3. Uncheck the checkbox labeled "Enable the updated checkout experience" and save
4. Set your store currency to EUR. Under **WooCommerce > Settings > General > Currency** `siteurl/wp-admin/admin.php?page=wc-settings&tab=general`
5. Go to the Payment Methods tab, at `siteurl/wp-admin/admin.php?page=wc-settings&tab=checkout&section=stripe&panel=methods`

**Assertions**
1. Click on the "Customize" button for several payment methods
2. Change their name and description
3. Click on "Save changes"
     <img width="700" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/83f13bce-74d1-4d81-9c62-732044f9e2e6">
4. Confirm that the name and description were saved:
    - The name and description of the payment methods you updated persist after reloading the settings page
    - The name and description of the payment methods you updated are displayed on the shortcode/classic checkout page
    - The name is displayed on the block checkout page (the description isn't displayed here)
<img width="300" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/7a0e6beb-f86e-4dba-9a8e-e4430a50777f">
<img width="300" alt="image" src="https://github.com/woocommerce/woocommerce-gateway-stripe/assets/41606954/8a0c28a5-3a88-412b-8bef-85ad0cbd8942">

5. Click on the "Customize" button for a payment method
6. Change its name and description
7. Click on "Cancel"
8. Confirm that the name and description weren't saved