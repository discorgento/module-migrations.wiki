Allows managing the eav attributes related to categories.
Import it as follows:
```php
private Migration\Facade\CategoryAttribute $categoryAttribute;

public function __construct(
    Migration\Context $context,
    Migration\Facade\CategoryAttribute $categoryAttribute
) {
    parent::__construct($context);
    $this->categoryAttribute = $categoryAttribute;
}
```

## `create($code, $data)`
Create a new attribute. Eg.:
```php
$this->categoryAttribute->create('origin_postcode', [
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
$this->categoryAttribute->create('origin_postcode', [
    'is_used_in_grid' => true,
]);
```

## `massUpdate($entityIds, $data)`
Mass update given categories. Notice that this updates given entity attribute values, not the attribute itself as in previous examples. Eg.:
```php
$categoryIds = [4, 5];
$this->categoryAttribute->massUpdate($categoryIds, [
    'description' => 'Clothes',
]);
```