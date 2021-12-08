## Make sure payment method names are correctly capitalized
> **Note**: For the following tests, here are the correct payment method name's capitalizations: `iDEAL`, `Sofort`, and `giropay`.

#### Make sure Stripe card's description has payment method names' correctly capitalized

- As a merchant, go to `WooCommerce > Settings > Payments`
- Select the `Stripe` payment method
- If account keys have been entered, make sure to remove them
- Ensure the `Get started with Stripe` card displays the capitalization of the payment methods, iDEAL and Sofort, correctly (see image below)
 
![image](https://user-images.githubusercontent.com/6844516/144537464-72d1212f-2b1e-41d8-8a6a-6640e6672beb.png)

#### Make sure admin notices have payment method names' correctly capitalized
- As a merchant, go to `WooCommerce > Settings > Payments`
- Enable `Stripe giropay`, `Stripe iDEAL`, and `Stripe Sofort`
- Refresh the page
- Ensure the notices at the top of the page displays the capitalization of the payment methods, iDEAL, giropay, and Sofort, correctly (see image below)

![image](https://user-images.githubusercontent.com/6844516/144658883-818d2592-40c9-4c87-a7e2-d28699ef1f0b.png)

#### Make sure admin "Payments" tab's title has payment method's name's correctly captialized

- As a merchant, go to `WooCommerce > Settings > Payments`
- Click on `Stripe giropay` link, to configure
- If account keys have not been entered, make sure to enter them
- Ensure the page's title at the top of the page displays the capitalization of `Stripe giropay` correctly (see image below)
  - Repeat this for `Stripe iDEAL` and `Stripe Sofort`

![image](https://user-images.githubusercontent.com/6844516/144780233-b631819d-6cd5-4fdf-be3c-5e9e111d73c4.png)

#### Make sure Sofort's checkout notice is correctly capitalized at checkout

- As a merchant, go to `WooCommerce > Settings > Payments`
- Enable `Stripe Sofort`
- Click on `Stripe Sofort` link, to configure
- If account keys have not been entered, make sure to enter them
- Go to `WooCommerce > Settings > General`
- Update the `Currency` field to "Euro" and click `Save changes`
- Next, as a customer, add an item to your cart and proceed to checkout
- Enter `Billing details` and select a country that is not supported by Sofort (e.g. France)
- Ensure notice that appears at the top of the page displays the capitalization of Sofort correctly (see image below)

![image](https://user-images.githubusercontent.com/6844516/144868956-7f47dae5-3170-41a5-885b-8dc898f03190.png)