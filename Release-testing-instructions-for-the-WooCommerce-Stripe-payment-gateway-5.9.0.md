## Make sure boleto works on classic checkout

- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to classic checkout
- Select Boleto as payment method
- Fill all fields (use Brazil as country, a [valid address](https://www.fakeaddressgenerator.com/World/Brazil_address_generator) , 812.005.580-22 as CPF)
- Click on Place order
- The boleto modal must show up
- Close the modal
- You must be redirected to success page
- As a merchant go to WooCommerce > Orders
- Last order must be on-hold
- Wait 4 minutes until stripe approves the payment
- Order must go to processing/completed
- Click to Edit the order
- Boleto must be the payment method shown
- The transaction id must be set
- Click on refund
- Only manual refund must be available

## Make sure retry works with boleto on classic checkout
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to classic checkout
- Select Boleto as payment method
- Fill all fields (use Brazil as country, a [valid address](https://www.fakeaddressgenerator.com/World/Brazil_address_generator) , 812.005.580-23 as CPF)
- Try to place order
- The error "Invalid Tax Id, please try again with a valid tax id" must show up
- Change CPF to 812.005.580-22
- Place order again
- The boleto modal must show up
- Close the modal
- You must be redirected to success page
- As a merchant go to WooCommerce > Orders
- Last order must be on-hold
- Wait 4 minutes until stripe approves the payment
- Order must go to processing/completed

## Make sure retry works changing payment method from boleto to card on classic checkout
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and Credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to classic checkout
- Select Boleto as payment method
- Fill all fields (use Brazil as country, a [valid address](https://www.fakeaddressgenerator.com/World/Brazil_address_generator) , 812.005.580-23 as CPF)
- Try to place order
- The error "Invalid Tax Id, please try again with a valid tax id" must show up
- Change payment method to card
- Use a valid card 4242 4242 4242 4242
- Place order again
- The order must be completed successfully
- The order must be set to processing/completed

## Make sure retry works changing payment method from card to boleto on classic checkout
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and Credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to classic checkout
- Select Card as payment method
- Use an invalid card 4000000000000002
- Try to place order
- The error "The card was declined." must show up
- Fill all fields (use Brazil as country, a [valid address](https://www.fakeaddressgenerator.com/World/Brazil_address_generator) , 812.005.580-22 as CPF)
- Place order
- Place order again
- The boleto modal must show up
- Close the modal
- You must be redirected to success page
- As a merchant go to WooCommerce > Orders
- Last order must be on-hold
- Wait 4 minutes until stripe approves the payment
- Order must go to processing/completed

## Make sure retry works with card on classic checkout
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and Credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to classic checkout
- Select Card as payment method
- Use an invalid card 4000000000000002
- Try to place order
- The error "The card was declined." must show up
- Use a valid card 4242 4242 4242 4242
- Place order again
- The order must be completed successfully
- The order must be set to processing/completed


## Make sure pay order page works with boleto after failed boleto on classic checkout
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to classic checkout
- Select Boleto as payment method
- Fill all fields (use Brazil as country, a [valid address](https://www.fakeaddressgenerator.com/World/Brazil_address_generator) , 812.005.580-23 as CPF)
- Try to place order
- The error "Invalid Tax Id, please try again with a valid tax id" must show up
- Go to My Account > Orders > click on pay button on last order 
- Select Boleto as payment method
- Use 812.005.580-22 as CPF
- Click on Pay order
- Boleto modal must show up
- Close the modal
- You must be redirected to success page
- As a merchant go to WooCommerce > Orders
- Last order must be on-hold
- Wait 4 minutes until stripe approves the payment
- Order must go to processing/completed
- Click to Edit the order
- Boleto must be the payment method shown
- The transaction id must be set
- Click on refund
- Only manual refund must be available

## Make sure pay order page works with credit card after failed boleto on classic checkout
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to classic checkout
- Select Boleto as payment method
- Fill all fields (use Brazil as country, a [valid address](https://www.fakeaddressgenerator.com/World/Brazil_address_generator) , 812.005.580-23 as CPF)
- Try to place order
- The error "Invalid Tax Id, please try again with a valid tax id" must show up
- Go to My Account > Orders > click on pay button on last order 
- Select Card as payment method(method name might be blank)
- Use a valid card 4242 4242 4242 4242
- Must redirect to success page
- Order must be set to processing/complete


## Make sure pay order page works with boleto after failed credit card on classic checkout
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to classic checkout
- Select Card as payment method
- Use an invalid card 4000000000000002
- Try to place order
- The error "The card was declined." must show up
- Go to My Account > Orders > click on pay button on last order 
- Select Boleto as payment method
- Click on Pay order
- Boleto modal must show up
- Close the modal
- You must be redirected to success page

## Make sure pay order page works with card after failed card on classic checkout
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to classic checkout
- Select Card as payment method
- Use an invalid card 4000000000000002
- Try to place order
- The error "The card was declined." must show up
- Go to My Account > Orders > click on pay button on last order 
- Select Card as payment method(method name might be blank)
- Use a valid card 4242 4242 4242 4242
- Must redirect to success page
- Order must be set to processing/complete

## Make sure country is validated during checkout
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to classic checkout
- Set any country but brazil 
- Set 812.005.580-23 as CPF
- Try to place order
- The error "This payment method is not available in the selected country" should show up

## Make sure zipcode is validated on classic checkout
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to classic checkout
- Fill all fields (use Brazil as country, a [valid address](https://www.fakeaddressgenerator.com/World/Brazil_address_generator) , 812.005.580-22 as CPF)
- Set 88330 as zipcode
- Try to place order
- The error "Billing Postcode / ZIP is not a valid postcode / ZIP." should show up

## Make sure it is possible to use boleto alone as a payment method on classic checkout

- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto only
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to classic checkout
- Select Boleto as payment method
- Fill all fields (use Brazil as country, a [valid address](https://www.fakeaddressgenerator.com/World/Brazil_address_generator) , 812.005.580-22 as CPF)
- Click on Place order
- The boleto modal must show up
- Close the modal
- You must be redirected to success page
- As a merchant go to WooCommerce > Orders
- Last order must be on-hold
- Wait 4 minutes until stripe approves the payment
- Order must go to processing/completed

## Make sure new settings work with UPE disabled
- This will only work on a completly fresh install. If UPE was enabled once it will not work unless it gets disabled via database
- As a Merchant Go to WooCommerce > Settings > Payments
- Click on Boleto
- Make sure the settings page is shown

## Make sure stock quantity is correctly handled when paying via classic checkout

- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Create a product with stock quantity set to 10
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add the product to cart
- Go to classic checkout
- Select Boleto as payment method
- Fill all fields. Use Brazil as country, a [valid address](https://www.fakeaddressgenerator.com/World/Brazil_address_generator)
- Set 812.005.580-23 as CPF
- Try to checkout
- It must fail
- Product stock quantity must still be 10
- Set 812.005.580-22 as CPF
- Click on Place order
- The boleto modal must show up
- Close the modal
- You must be redirected to success page
- As a merchant go to WooCommerce > Orders
- Last order must be on-hold
- The product stock quantity must be 9 now
- Wait 4 minutes until stripe approves the payment
- The product stock quantity must still be 9
- Order must go to processing/completed

## Make sure stock quantity is correctly handled when paying via pay order

- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Create a product with stock quantity set to 10
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add the product to cart
- Go to classic checkout
- Select Boleto as payment method
- Fill all fields. Use Brazil as country, a [valid address](https://www.fakeaddressgenerator.com/World/Brazil_address_generator)
- Set 812.005.580-23 as CPF
- Try to checkout
- It must fail
- Product stock quantity must still be 10
- Go to My Account > Orders > click on pay button on last order 
- Select Boleto as payment method
- Use 812.005.580-22 as CPF
- Click on Pay order
- Boleto modal must show up
- Close the modal
- You must be redirected to success page
- As a merchant go to WooCommerce > Orders
- Last order must be on-hold
- Product quantity must be 9 now
- Wait 4 minutes until stripe approves the payment
- Product quantity must still be 9
- Order must go to processing/completed