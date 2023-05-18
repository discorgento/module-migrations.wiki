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

## Inherit Methods
> 💡 **Tip:** all eav attribute capabilities are available for this entity:  
https://github.com/discorgento/module-migrations/wiki/Eav-Attributes