There are dedicated facades for each type of entity as can be seen [here](https://github.com/discorgento/module-migrations/wiki), and all of them share these common methods described below.

## `create($code, $data)`
Create a new attribute with given data, just as you would do in the native $this->eavSetup->addAttribute() method:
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

## `createIfNotExists($code, $data)`
Similar to `create()`, but will ignore the attribute creation if it already exists (instead of throwing an exception).

## `update($code, $data)`
Updates an existing eav attribute of the entity:
```php
$this->productAttribute->create('origin_postcode', [
    'required' => true,
]);
```

## `exists($code)`
Check if an attribute with the given code already exists for the entity:
```php
$this->customerAttribute->exists('is_vip');
```