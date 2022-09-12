Allows managing the eav attributes related to products. Import it as follows:
```php
private Migration\Facade\ProductAttribute $productAttribute;

public function __construct(
    Migration\Context $context,
    Migration\Facade\ProductAttribute $productAttribute
) {
    parent::__construct($context);
    $this->productAttribute = $productAttribute;
}
```

## Inherit Methods
> 💡 **Tip:** The same as [Category Attributes](https://github.com/discorgento/module-migrations/wiki/Category-Attributes) applies here, alongside the product exclusive ones listed below.

## `createDropdown($code, $label, $values, $config = [])`
Create a new dropdown attribute. Eg.:
```php
$this->productAttribute->createDropdown('sizes', "Clothes Size", ['P', 'M', 'G']);
```

## `assignToAttributeSet($code, $options = [])`
Well, it's pretty much what the name implies. Assign to default if no option is supplied.
Eg.:
```php
$this->productAttribute->assignToAttributeSet('my_new_attribute', [
    'attribute_set_id' => 1,
    'group_id' => 'General',
    'sort_order' => 30,
]);
```
