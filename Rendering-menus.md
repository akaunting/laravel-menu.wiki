To render the menu you can use the `render` or `get` method of facade or put the use the menu name as helper parameter.

```php
menu('navbar')

Menu::render('navbar');

Menu::get('navbar');
```

You can also set which style to present the menu in the second parameter.

```php
menu()->render('navbar', 'navbar-right');
```

Or you may also set which view to present the menu.

```php
menu()->render('navbar', 'menu::nav-tabs');
```