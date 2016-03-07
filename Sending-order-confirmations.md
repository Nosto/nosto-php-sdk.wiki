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
    $service = new NostoServiceOrder($account);
    $service->confirm($order, $customerId);
} catch (NostoException $e) {
    // handle error
}
.....
```