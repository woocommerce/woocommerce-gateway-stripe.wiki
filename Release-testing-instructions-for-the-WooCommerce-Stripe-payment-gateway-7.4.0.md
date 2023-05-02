## Test subscription renewal for subscriptions without parent order

1. Create a new subscription in the wp-admin and do not assign a parent order.
2. Add the Stripe payment method to the newly created subscription.
3. Save the subscription.
4. Go to the subscription edit page and click on Subscription Actions, then choose Process renewal.
5. Verify that the renewal order can be paid and that the subscription is updated accordingly.