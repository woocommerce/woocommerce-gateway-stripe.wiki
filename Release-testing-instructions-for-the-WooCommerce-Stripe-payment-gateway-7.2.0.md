Release testing instructions for the WooCommerce Stripe payment gateway 7.2.0

## Hide Express Checkout box in checkout block when Express checkout is disabled.

* Go to WooCommerce >  Settings > Payments > Stripe.
* Uncheck "Apple Pay/Google Pay" in the Stripe settings and save changes.

<img width="802" alt="image" src="https://user-images.githubusercontent.com/1025173/221945015-9cd4efb8-186f-4305-84fb-73b37fd80145.png">

* Add something to your cart and go to a page with the checkout block.
* Before the fix, the PRB box would render (but be empty). After the fix, the PRB box should not be shown if "Enable express checkouts" is not checked.

| Before  | After |
| ------------- | ------------- |
| <img width="719" alt="image" src="https://user-images.githubusercontent.com/1025173/221945308-1a77c815-9e30-4c4d-a05b-b933ce046065.png"> | <img width="697" alt="image" src="https://user-images.githubusercontent.com/1025173/221945454-b1252f29-c251-4d22-96da-1eadf8062b58.png">  |

