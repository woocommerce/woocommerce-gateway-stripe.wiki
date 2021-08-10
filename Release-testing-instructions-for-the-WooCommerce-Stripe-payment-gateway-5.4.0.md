## Table of Contents

- [Ensure payment dialog won't ask for Shipping details when no Shipping Zones are defined](#ensure-payment-dialog-won't-ask-for-Shipping-details-when-no-Shipping-Zones-are-defined)
- [Ensure an order with a custom order status is updated properly during payment processing](#ensure-an-order-with-a-custom-order-status-is-updated-properly-during-payment-processing)


## Ensure payment dialog won't ask for Shipping details when no Shipping Zones are defined

1. Make sure Payment Request Buttons is enabled on Stripe. You can enable Payment Request Buttons in the WooCommerce > Settings > Payments > Stripe > Payment Request Buttons save settings.

<img width="695" alt="image" src="https://user-images.githubusercontent.com/13835680/125148867-cd0a2b00-e124-11eb-841f-08976056c05e.png">

2. Go to  WooCommerce > Settings > Shipping and make sure the Shipping zones section is empty.

<img width="695" alt="Screen Shot 2021-08-03 at 12 01 57 AM" src="https://user-images.githubusercontent.com/1025173/127960575-2975995d-41e2-411f-bbb9-b440928a04e6.png">

3. Create a simple product. Add a price. Just make sure the product is not virtual.
4. Navigate to the product page.
5. Make sure the PRB is visible. Click PRB.
6. Make sure the Payment modal (Google Pay or Apple Pay) does not ask for a Shipping Address.

<img width="529" alt="Screen Shot 2021-08-03 at 12 06 10 AM" src="https://user-images.githubusercontent.com/1025173/127960847-e7adfdeb-694f-4a4c-8562-bbed86989586.png">


## Ensure an order with a custom order status is updated properly during payment processing

> **Note:** Webhooks must be configured correctly for the testing to work correctly.

> **Note:** You must install the [WooCommerce Blocks](https://wordpress.org/plugins/woo-gutenberg-products-block/) plugin for the **Draft** order status to be available.

1. Make sure payments are captured immediately by going to **WooCommerce > Settings > Payments > Stripe – Credit Card (Stripe)**, make sure **Capture** is toggled on, and click **Save changes**.
2. Install and activate the [Code Snippets](https://wordpress.org/plugins/code-snippets/) plugin.
3. Go to **Snippets > Add new**
4. Copy the following snippet into the **Code** text area. You can choose any name you want.

```php
function add_draft_to_allowed_payment_processing_statuses( $statuses ) {
	if ( ! in_array( 'checkout-draft', $statuses ) ) {
		$statuses[] = 'checkout-draft';
	}
	return $statuses;
}
add_filter( 'wc_stripe_allowed_payment_processing_statuses', 'add_draft_to_allowed_payment_processing_statuses' );
```

<img width="967" alt="image" src="https://user-images.githubusercontent.com/13835680/128262187-2b0bc3fd-d263-4051-b3f5-86686cbdb2a6.png">

5. Make sure **Run snippet everywhere** is toggled
6. Click **Save changes and activate**
7. Go to **WooCommerce > Orders** and click **Add Order**
8. Set the order status to **Draft**
9. Select the customer for your current account — or any account you have access to on your site. The customer details should be filled in automatically.

<img width="893" alt="image" src="https://user-images.githubusercontent.com/13835680/128262549-3eafe408-c729-4b69-84bf-b52a9a792e0b.png">

10. Click **Add item(s)** followed by **Add product(s)** and add any product to the order.

<img width="893" alt="image" src="https://user-images.githubusercontent.com/13835680/128262620-ec5ed835-071a-464f-8cb6-2bd010a0cc18.png">

<img width="893" alt="image" src="https://user-images.githubusercontent.com/13835680/128262716-d0c82e8a-8e87-462c-a1d3-a63534dd9a99.png">

11. Click **Create**
12. Click **Customer payment page**
13. Pay for the order with a 3DS card: `4000000000003220`
14. Go back to the order details page
15. Make sure the order status has changed to **Processing** (or **completed** for digital orders).
16. Turn off immediate payment capture by going to **WooCommerce > Settings > Payments > Stripe – Credit Card (Stripe)**, make sure **Capture** is toggled off, and click **Save changes**. 
17. Repeat steps 2-14 (create a draft order, pay through the **Customer payment page** page)
18. Make sure the order status has changed to **On hold**.
19. Make sure there is a note that starts with `Stripe charge authorized (Charge ID: ch_xyz).`
20. Change the payment status to **Processing**
21. Make sure a note has appeared that says `Stripe charge complete (Charge ID: ch_3JKqQ7KFePZ3MR450VtiEw3i)`

Repeat these testing instructions with the following conditions:

1. Use a non-3DS card and make sure everything behaves the same.
2. Add a product to the draft order that has stock and make sure the stock management behaves in the following ways:
    - Stock is not reduced when the order is created (after step 11)
    - (For immediate capture) stock is reduced after payment (after step 13)
    - (For manual capture) stock is reduced after authorization (after step 20)
    - **Tip:** To add stock to a product go to **Products**, select any product, go to **Inventory**, toggle **Manage stock?** on, change **Stock quantity** to a positive number, and click **Update**.