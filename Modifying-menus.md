After we create a menu, maybe we need to add other additional menus. You may modify menu via the `->modify` method.

``` php
menu()->modify('navbar', function ($menu) {
    $menu->add([
        'title' => 'Foo',
        'url' => 'bar',
    ]);
});