**NOTE: Support for HPOS is experimental at the moment. These instructions are for testing and development purposes only.**

1. Create a new store.
2. Install and setup, [WooCommerce](https://wordpress.org/plugins/woocommerce/), the [WooCommerce Stripe Payment Gateway](https://wordpress.org/plugins/woocommerce-gateway-stripe/), and [Code Snippets](https://wordpress.org/plugins/code-snippets/).
3. Go to **Snippets &rarr; Add new** and create a snippet with the following code:

```php
add_action( 'woocommerce_init', function () {
	if ( class_exists('\Automattic\WooCommerce\Utilities\FeaturesUtil') ) {
		\Automattic\WooCommerce\Utilities\FeaturesUtil::allow_enabling_features_with_incompatible_plugins();
		\Automattic\WooCommerce\Utilities\FeaturesUtil::allow_activating_plugins_with_incompatible_features();
	}
});
```

4. Save the snippet and make sure it's active everywhere.

<p align="center">
<img width="700" alt="image" src="https://user-images.githubusercontent.com/13835680/214192355-31485704-a9b0-4015-ac01-53c3ae164751.png">
</p>

5. Go to **WooCommerce &rarr; Settings**.
6. Go to **Advanced**.
7. Go to **Features**.
8. Enable the **High-Performance Order Storage (COT)** feature and click **Save changes**.

<p align="center">
<img width="700" alt="image" src="https://user-images.githubusercontent.com/13835680/214193448-c5951ed1-fb3a-408a-91c3-6076afa0ef67.png">
</p>

9. Go to **Custom data stores**.
10. If you see a warning saying "There are <number> orders pending sync!":
    - Enable **Keep the posts table and the orders tables synchronized** and click **Save changes**. The warning will say synchronization is in progress.
    - Wait for ~1 minute and then reload the page. Repeat until the warning goes away.

| Before | After |
|:---:|:---:|
| <img width="958" alt="image" src="https://user-images.githubusercontent.com/13835680/214193605-5b616ff9-9a05-4054-b518-2489638e8202.png"> | <img width="958" alt="image" src="https://user-images.githubusercontent.com/13835680/214193808-ba774c60-8500-45b7-a217-a2980b9bed7a.png"> |

11. Enable **Use the WooCommerce orders tables**, make sure **Keep the posts table and the orders tables synchronized** is disabled, and click **Save changes**.

<p align="center">
<img width="958" alt="image" src="https://user-images.githubusercontent.com/13835680/214194007-b6420a26-d186-4dfa-9334-dae7fd9168de.png">
</p>

