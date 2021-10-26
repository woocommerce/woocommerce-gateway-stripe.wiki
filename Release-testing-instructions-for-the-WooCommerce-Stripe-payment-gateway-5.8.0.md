## Make sure Cart Block updates are applied to the Payment Request

> **Note:** This test requires that you have the [WooCommerce Blocks](https://wordpress.org/plugins/woo-gutenberg-products-block/) extension installed on your store.

1. Add a product to your cart.
2. Go to the page containing the Cart Block.
3. Click the Payment Request Button (Apple Pay/Google Pay/Chrome Payment Request).
4. Note the list of items and the total.
5. Click **Cancel** to cancel the payment.
6. Change the number of items in the cart.
7. Click the Payment Request Button again.
8. Make sure the list of items and the total have been updated.

## Make sure Payment Requests can be cancelled multiple times in the Cart Block

> **Note:** This test requires that you have the [WooCommerce Blocks](https://wordpress.org/plugins/woo-gutenberg-products-block/) extension installed on your store.

1. Add a product to your cart.
2. Go to the page containing the Cart Block.
3. Click the Payment Request Button (Apple Pay/Google Pay/Chrome Payment Request).
4. Click **Cancel** to cancel the payment.
5. Click the Payment Request Button again.
6. Click **Cancel** to cancel the payment.
7. Change the number of items in the cart.
8. Click the Payment Request Button again.
9. Click **Cancel** to cancel the payment.
10. Click the Payment Request Button again.
11. Click **Cancel** to cancel the payment.
12. Make sure you can interact with the Payment Request Button (i.e. button is clickable, and not greyed out).
13. Change the number of items in the cart.
14. Again, make sure the Payment Request Button is still active (i.e. button is clickable, and not greyed out).