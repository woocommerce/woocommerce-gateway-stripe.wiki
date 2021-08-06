## Table of Contents

* [Checkout with iDEAL](#checkout-with-ideal)
* [Checkout with Sofort](#checkout-with-sofort)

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
11. Go to **WooCommerce > Orders**
12. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.

## Checkout with Sofort

> **Note:** Sofort is not supported with WooCommerce Blocks. You must use a checkout page with the `[woocommerce_checkout]` shortcode.

> **Note:** You'll need an address in Germany to pay via Sofort. You can generate a fake address that will work [here](https://www.fakeaddressgenerator.com/World/Germany_address_generator).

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
12. Go to **WooCommerce > Orders**
13. Find the order you just created (see order number from step 10) and make sure the status is set to **Processing**.
    * **Note:** If the product you purchased is digital the order should be set to **Completed**.
