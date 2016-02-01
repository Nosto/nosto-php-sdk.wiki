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