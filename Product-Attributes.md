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
> 💡 **Tip:** The same as [Category Attributes](https://github.com/discorgento/module-migrations/wiki/Category-Attributes#createcode-data) applies here, alongside the product exclusive ones listed below.

## `createDropdown($code, $label, $values, $config = [])`
Create a new dropdown attribute. Eg.:
```php
$this->productAttribute->createDropdown('sizes', "Clothes Size", ['P', 'M', 'G']);
```

## `assignToAttributeSet($code, $options = [])`
Simulates the process of navigating to "Stores->Attribute Set" and assigning an attribute there.
Eg.:
```php
$this->productAttribute->assignToAttributeSet('my_new_attribute', [
    'attribute_set_id' => 11, // check eav_attribute_set table
    'group_id' => 41, // check eav_attribute_group table
    'sort_order' => 20, // check eav_attribute table, take a look at the sort_order of the attribute before yours and increment it a bit
]);
```
