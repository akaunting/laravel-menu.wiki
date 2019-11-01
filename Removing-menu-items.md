To remove menu items, you can use `removeBy` method from `Akaunting\Menu\MenuBuilder` class.

```php
$menu = menu()->instance('sidebar');

$menu->removeBy('title', 'My Profile');

$menu->removeBy('url', 'profile');
```

You may also use `removeByTitle` helper method to remove the menu item by its title.

```php
$menu = menu()->instance('sidebar');

$menu->removeByTitle('My Profile');
```