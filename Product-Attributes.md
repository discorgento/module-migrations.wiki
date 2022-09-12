Allows managing the eav attributes related to products.
Import it as follows:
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

## `create($code, $data)`
Create a new attribute. Eg.:
```php
$this->productAttribute->create('origin_postcode', [
    'global' => $this->productAttribute::SCOPE_GLOBAL,
    'comparable' => false,
    'filterable' => false,
    'group' => 'General',
    'input' => 'text',
    'is_filterable_in_grid' => true,
    'is_used_in_grid' => false,
    'is_visible_in_grid' => false,
    'required' => false,
    'searchable' => false,
    'type' => 'varchar',
    'unique' => false,
    'used_in_product_listing' => false,
    'user_defined' => false,
    'visible_on_front' => false,
    'visible' => true,
]);
```

## `update($code, $data)`
Well, it's pretty much what the name implies. Eg.:
```php
$this->productAttribute->create('origin_postcode', [
    'is_used_in_grid' => true,
]);
```

## `massUpdate($entityIds, $data)`
Mass update given products. Updates the entity attribute values, not the attribute itself as in previous examples. Eg.:
```php
$productIds = [1, 2, 3];
$this->productAttribute->massUpdate($productIds, [
    'price' => 799.9,
]);
```