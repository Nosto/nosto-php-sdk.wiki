Sending order confirmations to Nosto is a vital part of the functionality. Order confirmations should be sent when an order has been placed in the shop. Many payment providers/gateways don't redirect back to a order-confirmation or a thank-you page after an order. This leads to incorrect abandoned-cart emails being sent or order-followup emails from not being sent. Another side effect would be incorrect analytics and conversion tracking in Nosto. 

Therefore, it is recommended to send the order confirmation immediately when the order is placed in the shop. Order confirmations can be sent two different ways:

* Matched orders; where we know the Nosto customer ID of the user who placed the order
* Unmatched orders: where we do not know the Nosto customer ID of the user who placed the order

The Nosto customer ID is set in a cookie `2c.cId` by Nosto and it is up to the platform to keep a link between users and the Nosto customer ID. It is recommended to tie the Nosto customer ID to the order or shopping cart instead of an user ID, as the platform may support guest checkouts.

```php
.....
try {
    /**
     * @var NostoOrderInterface $order
     * @var NostoAccount $account
     * @var string $customerId
     */
    NostoOrderConfirmation::send($order, $account, $customerId);
} catch (NostoException $e) {
    // handle error
}
.....
```

### Other programming languages and non SDK implementations

In case you are unable to use our PHP SDK you can still use the order confirmation API. Order confirmations must be sent using POST method to URL https://api.nosto.com/visits/order/confirm/$m/$v where `$m` is the merchant id and `$v` is the cookie id set by Nosto. Please note that you need to store the cookie id in your backend and provide that during the order confirmation and API call.  

Example of JSON payload looks like this:
```json
{
  "order_number":"1001",
  "buyer":{
    "first_name":"Test",
    "last_name":"User",
    "email":"testuser@nosto.com"
  },
  "created_at":"2016-09-19 12:13:32",
  "payment_provider":"cashondelivery",
  "purchased_items":[
    {
      "product_id":"123",
      "quantity":1,
      "name":"Aviator Sunglasses",
      "unit_price":"99.00",
      "price_currency_code":"EUR"
    },
    {
      "product_id":"321",
      "quantity":1,
      "name":"Alpaca Throw",
      "unit_price":"199.90",
      "price_currency_code":"EUR"
    }
  ],
  "order_status_code":"pending",
  "order_status_label":"Pending"
}
```
 