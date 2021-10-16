## Ensure you can use a payment method that's converted to SEPA after being saved to make other payments

1. Enable [the new checkout experience](https://github.com/woocommerce/woocommerce-gateway-stripe/wiki/Release-testing-instructions-for-the-WooCommerce-Stripe-payment-gateway-5.6.0#how-to-test-the-new-payment-experience---universal-payment-element-upe) and Bancontact within that new experience.
1. Set up WooCommerce Subscriptions with a subscription product with a free trial.
1. Go to checkout with that product and use Bancontact to make the payment.
1. Authorize the transaction.
1. Order should complete successfully and the Order Received page should show the correct payment method (Bancontact).
1. Select the Subscription (either from the Order Received page or your Accounts page) and confirm that the Bancontact payment method is listed as the payment method for the subscription.
1. Ensure that this payment method is saved as a SEPA Direct Debit in your Account's list of saved payment methods.
1. Ensure that you can complete a checkout for a different product with this saved payment method.

