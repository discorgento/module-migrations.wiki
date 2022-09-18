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
// Assign to "Marketplace" attribute set, into the "Shipping Quote" group, after the "fragile" attribute
$this->productAttribute->assignToAttributeSet(
    'use_external_shipping', // attribute code to assign
    'Marketplace', // (optional) attribute set, fallback to "Default"
    'Shipping Quote', // (optional) group name, fallback to the default one, usually "General"
    'fragile' // (optional) put your attribute after this one
);
```

## `unassignFromAttributeSet($attributeCode, $attributeSetId = null)`
Pretty much what the name implies.
```php
// Assign to "Marketplace" attribute set, into the "Shipping Quote" group, after the "fragile" attribute
$this->productAttribute->unassignFromAttributeSet(
    'use_external_shipping', // attribute code to assign
    'Marketplace', // (optional) attribute set, fallback to "Default"
);
```