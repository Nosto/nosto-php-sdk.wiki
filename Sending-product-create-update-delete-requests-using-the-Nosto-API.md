When a product changes in the store, stock is reduced, price is updated etc. it is recommended to send an API request
to Nosto to handle the updated product info. This is also true when adding new products as well as deleting existing ones.
This is done to update the recommendations including that product so that the newest information can be shown to the users
on the site.

###Creating new products:

```php
    .....
    try {
        /**
         * @var NostoProductInterface $product
         * @var NostoAccount $account
         */
        $service = new NostoServiceProduct($account);
        $service->addProduct($product);
        $service->create();
    } catch (NostoException $e) {
        // handle error
    }
    .....
```

_Note: you can call `addProduct` multiple times to add more products to the request. This way you can batch create products._

###Updating existing products:

```php
    .....
    try {
        /**
         * @var NostoProductInterface $product
         * @var NostoAccount $account
         */
        $service = new NostoServiceProduct($account);
        $service->addProduct($product);
        $service->update();
    } catch (NostoException $e) {
        // handle error
    }
    .....
```

_Note: you can call `addProduct` multiple times to add more products to the request. This way you can batch update products._

###Deleting existing products:

```php
    .....
    try {
        /**
         * @var NostoProductInterface $product
         * @var NostoAccount $account
         */
        $service = new NostoServiceProduct($account);
        $service->addProduct($product);
        $service->delete();
    } catch (NostoException $e) {
        // handle error
    }
    .....
```

_Note: you can call `addProduct` multiple times to add more products to the request. This way you can batch delete products._