_Note: this feature has been deprecated in favor of the create/update/delete functionality._

When a product changes in the store, stock is reduced, price is updated etc. it is recommended to send an API request
to Nosto that initiates a product "re-crawl" event. This is done to update the recommendations including that product
so that the newest information can be shown to the users on the site.

Note: the $product model needs to include only `productId` and `url` properties, all others can be omitted.
Note: you can call `addProduct` multiple times to add more products to the request. This way you can batch re-crawl products.

```php
.....
try {
    /**
     * @var NostoProductInterface $product
     * @var NostoAccount $account
     */
    $service = new NostoServiceRecrawl($account);
    $service->addProduct($product);
    $service->send();
} catch (NostoException $e) {
    // handle error
}
.....
```