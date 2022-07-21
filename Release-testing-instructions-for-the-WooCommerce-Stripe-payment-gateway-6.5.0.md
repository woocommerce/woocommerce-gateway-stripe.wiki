## Stripe Link Payment Method

### Add Link option in admin

1. go to Settings -> Payments -> Stripe -> Settings
2. Under "Advanced settings" at the bottom, nable "the new checkout experience "
3. Stripe Link payment method should be visible
<img width="1178" alt="Screenshot 2022-06-29 at 09 40 52" src="https://user-images.githubusercontent.com/82826872/176369043-9ed3e1da-1b60-45b7-877f-4cc617aab322.png">

### Move billing email field to top

1. Enable StripeLink gateway under **Payments accepted on checkout.**
2. Add a Product to your Cart and navigate to the Checkout page.
3. Verify the Email field is the first field under the Billing information section.

### Link in checkout form

1. Enable Link payment method
2. create an order, go to checkout page and complete all checkout fields. Select also **1click payment...** under credit card fields

<img width="309" alt="Screenshot 2022-04-15 at 12 28 30" src="https://user-images.githubusercontent.com/82826872/163554151-4246b37b-8738-4abb-af52-d756d1fb718a.png">

3. finish the order
4. create another order, go to checkout page and complete the email
5. a pop-up should be shown to type the pin ( 0 0 0 0 0 0 for tests )

<img width="473" alt="Screenshot 2022-04-15 at 12 30 45" src="https://user-images.githubusercontent.com/82826872/163554327-6ade6be7-7896-4bed-bf97-9559e4f9fed3.png">

6. all checkout billing fields should be completed
7. the order should be completed without errors.
8. test the above with different **Shipping Options** (Woocommerce -> Settings -> Shipping -> Shipping destination)

<img width="600" alt="Screenshot 2022-07-20 at 17 02 45" src="https://user-images.githubusercontent.com/82826872/180001981-30340534-af66-45f5-8d8b-32cfbfe24c19.png">


### Add Stripe Link button if email is pre-filled

1. Navigate to Settings -> Payment Methods and enable Link payment method.
2. Make an order to save your email address for the next order.
3. Add another product and navigate to the checkout page.

<img width="544" alt="Screenshot 2022-07-19 at 14 04 27" src="https://user-images.githubusercontent.com/8667118/179736571-c189386e-88c4-43bb-ba19-2f1882aa9a13.png">

4. Verify the Link button is displayed next to the email field when the email is prefilled.


### Add Link to WooCommerce Checkout block


1. Navigate to Settings -> Payment Methods and enable Link payment method.
2. Install the https://github.com/woocommerce/woocommerce-blocks plugin.
3. Create a new page and Checkout block.
4. Verify that StripeLink is working correctly in the block.