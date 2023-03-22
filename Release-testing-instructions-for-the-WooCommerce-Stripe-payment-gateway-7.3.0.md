Release testing instructions for the WooCommerce Stripe payment gateway 7.3.0

## The payment request is updated when product add-ons are changed

1. Install the official `product add-ons` plugin: https://woocommerce.com/products/product-add-ons/

2. Go to `Products > Add-ons` and click `Create New` to create a new product add-on.

3. In the `add-on fields` section, create a new `Short Text` field. Make sure it is applied to all products and has `adjust price` enabled with a flat fee of 2. 

![image](https://user-images.githubusercontent.com/4153905/226941684-af0d6ecd-1007-4eb1-9b81-b252cd537b2c.png)

4. Visit any product, and add some text in the add-on field so the  extra price is added. 
Notice how the product price is correctly set to 2 (90 base price + add-on price of 2).

![image](https://user-images.githubusercontent.com/4153905/226941848-7f317b44-929d-450b-a153-f91cd9405e2e.png)

5. Press the `Buy with Google Pay` button on that same page. The Google payment modal appears and the price should be the total product price, including the add-on price ($92). 

_The amount will be different depending on the product you are using for test. The value should be the product price + add-on price ($2). If your product is priced at $10 and the add-on is priced at $2. you should expect the value in the payment request to be $12._