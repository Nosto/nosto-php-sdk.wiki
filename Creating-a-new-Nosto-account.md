A Nosto account is needed for every shop and every language within each shop.

```php
    .....
    try {
        /** @var NostoAccountMetaInterface $meta */
        /** @var NostoAccount $account */
        $service = new NostoServiceAccount();
        $account = $service->create($meta);
        // save newly created account according to the platforms requirements
        .....
    } catch (NostoException $e) {
        // handle failure
        .....
    }
    .....
```