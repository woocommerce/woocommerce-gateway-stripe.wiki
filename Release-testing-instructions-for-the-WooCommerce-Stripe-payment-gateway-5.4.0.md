## Ensure payment dialog won't ask for Shipping details when no Shipping Zones are defined.

1. Make sure Payment Request Buttons is enabled on Stripe. You can enable Payment Request Buttons in the WooCommerce > Settings > Payments > Stripe > Payment Request Buttons save settings.

<img width="695" alt="image" src="https://user-images.githubusercontent.com/13835680/125148867-cd0a2b00-e124-11eb-841f-08976056c05e.png">

2. Go to  WooCommerce > Settings > Shipping and make sure the Shipping zones section is empty.

<img width="695" alt="Screen Shot 2021-08-03 at 12 01 57 AM" src="https://user-images.githubusercontent.com/1025173/127960575-2975995d-41e2-411f-bbb9-b440928a04e6.png">

3. Create a simple product. Add a price. Just make sure the product is not virtual.
4. Navigate to the product page.
5. Make sure the PRB is visible. Click PRB.
6. Make sure the Payment modal (Google Pay or Apple Pay) does not ask for a Shipping Address.

<img width="529" alt="Screen Shot 2021-08-03 at 12 06 10 AM" src="https://user-images.githubusercontent.com/1025173/127960847-e7adfdeb-694f-4a4c-8562-bbed86989586.png">