### Creating an account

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

### Deleting an Account

This should be used when you delete a Nosto account for a shop. It will notify Nosto that this account is no longer used.

```php
try {
    /** @var NostoAccount $account */
    $service = new NostoServiceAccount();
    $service->delete($account);
} catch (NostoException $e) {
    // handle failure
}
```