Release testing instructions for the WooCommerce Stripe payment gateway 6.9.0

## Boleto voucher expiration
### Add voucher expiration setting
1. Go to WooCommerce > Payments > All payment Methods > Stripe Boleto
1. Check `Enable Boleto` and complete the boleto settings
1. See expiration field
1. Try to update the expiration
1. Refresh the page
1. See the expiration persists
<img width="744" alt="Screen Shot 2022-09-29 at 9 02 04 AM" src="https://user-images.githubusercontent.com/56378160/193081426-a38607f6-98f9-45b4-a16e-ba8d4db58f12.png">


### Check voucher expiration field does not appear in other payment gateways
1. Go to WooCommerce > Payments > All payment Methods > select any payment gateways ( ex. Stripe Bancontact )
1. Should not see expiration field
<img width="738" alt="Screen Shot 2022-09-29 at 9 02 40 AM" src="https://user-images.githubusercontent.com/56378160/193081526-0186ecf3-659f-424a-ab3e-b844e251ae3b.png">


### Check out with Boleto
1. Go to WooCommerce > Payments > All payment Methods > Stripe Boleto
1. Check `Enable Boleto` and complete the boleto settings
1. Go to WooCommerce -> General -> Set currency to Brazilian real
1. On the checkout page, select the country Brazil and type in the address
1. Select Boleto as the payment method
1. CPF/CNPJ: `000.000.000-00`
<img width="326" alt="Screen Shot 2022-09-29 at 9 10 25 AM" src="https://user-images.githubusercontent.com/56378160/193083228-4dddac52-c928-469c-a818-0a793bf3dc1f.png">

