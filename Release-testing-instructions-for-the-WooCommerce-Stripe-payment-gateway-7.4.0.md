## Test subscription renewal for subscriptions without parent order

> **Note**
> You must have subscriptions installed for this test.

> **Note**
> You can not use `INR` as a currency during this test.

1. Go to **wp-admin &rarr; WooCommerce &rarr; Subscriptions** and click **Add subscription**.
2. Add a subscription product to the order by clicking **Add item(s) &rarr; Add product(s)**, search for a product, and click **Add**

<img width="507" alt="image" src="https://user-images.githubusercontent.com/13835680/235804410-60a866e3-345e-47ae-84de-33d3c2bedcab.png">

3. Set the subscription status to **Active**.
4. Add a customer to the subscription. It can be any customer account, e.g. the one you're already logged into.
5. Save the subscription by clicking **Update**.

<img width="900" alt="image" src="https://user-images.githubusercontent.com/13835680/235804759-7d635015-e334-42a7-aab8-0feb0181dc9f.png">

6. From the subscription details page, click **Customer add payment method page**, and add a payment method as usual, e.g. `4242 4242 4242 4242`. You may run into an issue add payment method page shows an error, see below for how to handle that.

<img width="900" alt="image" src="https://user-images.githubusercontent.com/13835680/235804893-654cfa7a-7517-498a-bdb4-ee227ee5c5aa.png">

<img width="500" alt="image" src="https://user-images.githubusercontent.com/13835680/235805246-e76f5c3d-a3af-4f0f-865e-bf040affa247.png">


7. Go back to **wp-admin &rarr; WooCommerce &rarr; Subscriptions** and open up the details page for the subscription you just added a payment method to.
8. Run the **Process renewal** action.

<img width="900" alt="image" src="https://user-images.githubusercontent.com/13835680/235805617-f2b83c0a-5933-4f6b-b58a-2ed9a266526d.png">

9. Make sure the renewal is processed successfully by making sure there's a new order and the order notes on the subscriptions look right; order status set to **Active**, new order created, etc.

<img width="900" alt="image" src="https://user-images.githubusercontent.com/13835680/235805990-6dcb495e-3609-4faa-8abe-ca3e3045d272.png">


