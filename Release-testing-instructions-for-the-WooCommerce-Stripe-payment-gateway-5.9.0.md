# Make sure no php error happens on Pay Order page when paying with invalid card
- With UPE disabled
- Add any product to card
- Go to checkout page
- Select card payment method
- Try to checkout with an invalid credit card on classic checkout 4000000000000002
- Go to pay My account > Orders > click on pay order
- Select Card as payment method
- Try to pay with invalid card again 4000000000000002
- The error Notice: `Undefined property: stdClass::$status in /var/www/html/public/wp-content/plugins/woocommerce-gateway-stripe/includes/class-wc-gateway-stripe.php on line 436 must not show up or be logged to debug.log`


# Make sure up to date data is sent to stripe via blocks checkout
- Activate UPE
- Go to WooCommerce > Settings > Payment > Activate Boleto
- Add any product to cart
- Go to Blocks checkout
- Fill the checkout fields. Set country as Botswana
- Select Boleto as payment method
- Click on place order
- The error "This payment method is not available on the selected country" will show up
- Change country to Brazil and a valid address/zipcode
- The error "'BW' is not a valid country for a Brazilian address ('BR' required)" must not show up.
- The Boleto modal must show up

# Make sure Boleto/OXXO works
Execute tests below with:
- UPE Disabled
- UPE Enabled
- UPE + Blocks checkout

> **Note:** It's important that [webhooks are set up correctly](https://woocommerce.com/document/stripe/#webhooks) for Boleto/OXXO payments to work correctly.

### Make sure boleto works 

- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to checkout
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

### Make sure retry works with boleto 
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to checkout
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

### Make sure retry works changing payment method from boleto to card 
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and Credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to checkout
- Select Boleto as payment method
- Fill all fields (use Brazil as country, a [valid address](https://www.fakeaddressgenerator.com/World/Brazil_address_generator) , 812.005.580-23 as CPF)
- Try to place order
- The error "Invalid Tax Id, please try again with a valid tax id" must show up
- Change payment method to card
- Use a valid card 4242 4242 4242 4242
- Place order again
- The order must be completed successfully
- The order must be set to processing/completed

### Make sure retry works changing payment method from card to boleto 
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and Credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to checkout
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

### Make sure retry works with card 
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and Credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to checkout
- Select Card as payment method
- Use an invalid card 4000000000000002
- Try to place order
- The error "The card was declined." must show up
- Use a valid card 4242 4242 4242 4242
- Place order again
- The order must be completed successfully
- The order must be set to processing/completed


### Make sure pay order page works with boleto after failed boleto 
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to checkout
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

### Make sure pay order page works with credit card after failed boleto 
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to checkout
- Select Boleto as payment method
- Fill all fields (use Brazil as country, a [valid address](https://www.fakeaddressgenerator.com/World/Brazil_address_generator) , 812.005.580-23 as CPF)
- Try to place order
- The error "Invalid Tax Id, please try again with a valid tax id" must show up
- Go to My Account > Orders > click on pay button on last order 
- Select Card as payment method(method name might be blank)
- Use a valid card 4242 4242 4242 4242
- Must redirect to success page
- Order must be set to processing/complete


### Make sure pay order page works with boleto after failed credit card 
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to checkout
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

### Make sure pay order page works with card after failed card 
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to checkout
- Select Card as payment method
- Use an invalid card 4000000000000002
- Try to place order
- The error "The card was declined." must show up
- Go to My Account > Orders > click on pay button on last order 
- Select Card as payment method(method name might be blank)
- Use a valid card 4242 4242 4242 4242
- Must redirect to success page
- Order must be set to processing/complete

### Make sure country is validated during checkout
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to checkout
- Set any country but brazil 
- Set 812.005.580-23 as CPF
- Try to place order
- The error "This payment method is not available in the selected country" should show up

### Make sure zipcode is validated 
- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to checkout
- Fill all fields (use Brazil as country, a [valid address](https://www.fakeaddressgenerator.com/World/Brazil_address_generator) , 812.005.580-22 as CPF)
- Set 88330 as zipcode
- Try to place order
- The error "Billing Postcode / ZIP is not a valid postcode / ZIP." should show up

### Make sure it is possible to use boleto alone as a payment method 

- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto only
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$5.00 and bellow R$49999.99 to cart
- Go to checkout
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

### Make sure new settings work with UPE disabled
- This will only work on a completly fresh install. If UPE was enabled once it will not work unless it gets disabled via database
- As a Merchant Go to WooCommerce > Settings > Payments
- Click on Boleto
- Make sure the settings page is shown

### Make sure stock quantity is correctly handled when paying via checkout

- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Create a product with stock quantity set to 10
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add the product to cart
- Go to checkout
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

### Make sure stock quantity is correctly handled when paying via pay order

- As a Merchant Go to WooCommerce > Settings
- Set currency to Brazilian Real
- Go to WooCommerce > Settings > Payments
- Activate Boleto and credit card
- Create a product with stock quantity set to 10
- Set country as Brazil on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add the product to cart
- Go to checkout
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





### Make sure OXXO works

- As a Merchant Go to WooCommerce > Settings
- Set currency to Mexican Pesos
- Go to WooCommerce > Settings > Payments
- Activate OXXO and credit card
- Set country as Mexico on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$10.00 and bellow R$10000.00 to cart
- Go to checkout
- Select OXXO as payment method
- Fill all fields (use Mexico as country, a [valid address](https://www.fakeaddressgenerator.com/All_countries/address1/country/Mexico))
- Click on Place order
- The OXXO voucher modal must show up
- Close the modal
- You must be redirected to success page
- As a merchant go to WooCommerce > Orders
- Last order must be on-hold
- Wait 4 minutes until stripe approves the payment
- Order must go to processing/completed
- Click to Edit the order
- OXXO must be the payment method shown
- The transaction id must be set
- Click on refund
- Only manual refund must be available

### Make sure retry works changing payment method from card to OXXO
- As a Merchant Go to WooCommerce > Settings
- Set currency to Mexican Pesos
- Go to WooCommerce > Settings > Payments
- Activate OXXO and credit card
- Set country as Mexico on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$10.00 and bellow R$10000.00 to cart
- Go to checkout
- Select card as payment method
- Fill all fields (use Mexico as country, a [valid address](https://www.fakeaddressgenerator.com/All_countries/address1/country/Mexico))
- Use 4000000000000002 as credit card
- Try to place order
- The error "The card was declined." must show up
- Change payment method to OXXO
- Use a valid card 4242 4242 4242 4242
- Place order again
- The OXXO voucher modal must show up
- Close the modal
- You must be redirected to success page
- As a merchant go to WooCommerce > Orders
- Last order must be on-hold
- Wait 4 minutes until stripe approves the payment
- Order must go to processing/completed

### Make sure retry works with card
- As a Merchant Go to WooCommerce > Settings
- Set currency to Mexican Pesos
- Go to WooCommerce > Settings > Payments
- Activate OXXO and credit card
- Set country as Mexico on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$10.00 and bellow R$10000.00 to cart
- Go to checkout
- Select card as payment method
- Fill all fields (use Mexico as country, a [valid address](https://www.fakeaddressgenerator.com/All_countries/address1/country/Mexico))
- Go to checkout
- Select Card as payment method
- Use an invalid card 4000000000000002
- Try to place order
- The error "The card was declined." must show up
- Use a valid card 4242 4242 4242 4242
- Place order again
- The order must be completed successfully
- The order must be set to processing/completed

### Make sure retry works with OXXO via pay order page
- As a Merchant Go to WooCommerce > Settings
- Set currency to Mexican Pesos
- Go to WooCommerce > Settings > Payments
- Activate OXXO and credit card
- Set country as Mexico on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$10.00 and bellow R$10000.00 to cart
- Go to checkout
- Select card as payment method
- Fill all fields (use Mexico as country, a [valid address](https://www.fakeaddressgenerator.com/All_countries/address1/country/Mexico))
- Go to checkout
- Select Card as payment method
- Use an invalid card 4000000000000002
- Try to place order
- The error "The card was declined." must show up
- Go to My Account > Orders > click on pay button on last order 
- Select OXXO as payment method
- Click on Pay order
- OXXO Voucher modal must show up
- Close the modal
- You must be redirected to success page
- As a merchant go to WooCommerce > Orders
- Last order must be on-hold
- Wait 4 minutes until stripe approves the payment
- Order must go to processing/completed
- Click to Edit the order
- OXXO must be the payment method shown
- The transaction id must be set
- Click on refund
- Only manual refund must be available


### Make sure retry works with card via pay order page
- As a Merchant Go to WooCommerce > Settings
- Set currency to Mexican Pesos
- Go to WooCommerce > Settings > Payments
- Activate OXXO and credit card
- Set country as Mexico on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$10.00 and bellow R$10000.00 to cart
- Go to checkout
- Select card as payment method
- Fill all fields (use Mexico as country, a [valid address](https://www.fakeaddressgenerator.com/All_countries/address1/country/Mexico))
- Go to checkout
- Select Card as payment method
- Use an invalid card 4000000000000002
- Try to place order
- The error "The card was declined." must show up
- Go to My Account > Orders > click on pay button on last order 
- Select Card as payment method(method name might be blank)
- Use a valid card 4242 4242 4242 4242
- Must redirect to success page
- Order must be set to processing/complete

### Make sure country is validated during checkout
- As a Merchant Go to WooCommerce > Settings
- Set currency to Mexican Pesos
- Go to WooCommerce > Settings > Payments
- Activate OXXO and credit card
- Set country as Mexico on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$10.00 and bellow R$10000.00 to cart
- Go to checkout
- Select OXXO as payment method
- Fill all fields (use Mexico as country, a [valid address](https://www.fakeaddressgenerator.com/All_countries/address1/country/Mexico))
- Go to checkout
- Set any country but mexico 
- Try to place order
- The error "This payment method is not available in the selected country" should show up

### Make sure OXXO works alone
- As a Merchant Go to WooCommerce > Settings
- Set currency to Mexican Pesos
- Go to WooCommerce > Settings > Payments
- Activate OXXO only
- Set country as Mexico on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$10.00 and bellow R$10000.00 to cart
- Go to checkout
- Select OXXO as payment method
- Fill all fields (use Mexico as country, a [valid address](https://www.fakeaddressgenerator.com/All_countries/address1/country/Mexico))
- Click on Place order
- The OXXO voucher modal must show up
- Close the modal
- You must be redirected to success page
- As a merchant go to WooCommerce > Orders
- Last order must be on-hold
- Wait 4 minutes until stripe approves the payment
- Order must go to processing/completed

### Make sure stock quantity is correctly handled when paying via checkout
- Create a product with stock quantity set to 10
- As a Merchant Go to WooCommerce > Settings
- Set currency to Mexican Pesos
- Go to WooCommerce > Settings > Payments
- Activate OXXO and credit card
- Set country as Mexico on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$10.00 and bellow R$10000.00 to cart
- Go to checkout
- Select OXXO as payment method
- Fill all fields (use Mexico as country, a [valid address](https://www.fakeaddressgenerator.com/All_countries/address1/country/Mexico))
- Click on Place order
- The OXXO voucher modal must show up
- Close the modal
- You must be redirected to success page
- As a merchant go to WooCommerce > Orders
- Last order must be on-hold
- The product stock quantity must be 9 now
- Wait 4 minutes until stripe approves the payment
- The product stock quantity must still be 9
- Order must go to processing/completed

### Make sure stock quantity is correctly handled when paying via pay order
- Create a product with stock quantity set to 10
- As a Merchant Go to WooCommerce > Settings
- Set currency to Mexican Pesos
- Go to WooCommerce > Settings > Payments
- Activate OXXO and credit card
- Set country as Mexico on [stripe dashboard](https://dashboard.stripe.com/settings/account) 
- As a shopper add any product over R$10.00 and bellow R$10000.00 to cart
- Go to checkout
- Fill all fields (use Mexico as country, a [valid address](https://www.fakeaddressgenerator.com/All_countries/address1/country/Mexico))
- Select Card as payment method
- Use an invalid card 4000000000000002
- Try to place order
- The error "The card was declined." must show up
- The product quantity must still be 10
- Go to My Account > Orders > click on pay button on last order 
- Select OXXO as payment method
- Click on Pay order
- OXXO Voucher modal must show up
- Close the modal
- You must be redirected to success page
- As a merchant go to WooCommerce > Orders
- Last order must be on-hold
- Product quantity must be 9
- Wait 4 minutes until stripe approves the payment
- Order must go to processing/completed
- Product quantity must still be 9

### Make sure new settings work with UPE disabled
- This will only work on a completly fresh install. If UPE was enabled once it will not work unless it gets disabled via database
- As a Merchant Go to WooCommerce > Settings > Payments
- Click on OXXO
- Make sure the settings page is shown

# Make sure the list of unavailable payment methods is displayed

- As a merchant, go to `WooCommerce > Settings > Payments > Stripe`
- In the `Payment methods` section, verify that the unavailable payment methods' icons appear at the bottom, next to the `Get more payment methods` button
- Also, note that if more than 3 payment methods are not available, a `+ # more` text element appears