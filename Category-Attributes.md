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
// we suggest checking the available fields here: https://mage2gen.com/?main_version=4
$this->categoryAttribute->create('bottom_description', [
    'type' => 'text',
    'label' => 'Description (Bottom)',
    'input' => 'textarea',
    'sort_order' => 50,
    'source' => '',
    'global' => 0,
    'visible' => true,
    'required' => false,
    'user_defined' => false,
    'default' => null,
    'group' => 'General Information',
    'backend' => ''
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