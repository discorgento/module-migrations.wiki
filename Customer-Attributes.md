Allows managing eav attributes related to customers.  
Use it as follows:
```php
public function __construct(
    Migration\Context $context,
    private Migration\Facade\CustomerAttribute $customerAttribute
) {
    parent::__construct($context);
}
```

## Common
All eav attributes capabilities: https://github.com/discorgento/module-migrations/wiki/Eav-Attributes