This package includes some presenter classes that are used for converting menus to HTML. By default, the generated menu style is `bootstrap navbar`. But, there are also several different menu styles.

You can apply the menu style via `->style()` method.

``` php
menu()->create('navbar', function($menu) {
    $menu->style('nav-pills');
});
```

Or you can set which presenter to present the menu style via `->setPresenter()` method.

```php
menu()->create('navbar', function($menu) {
    $menu->setPresenter(\Akaunting\Menu\Presenters\Bootstrap3\NavTab::class);
});
```

You can also set which style of presenter when you rendering a menu.

```php
menu()->render('navbar', 'navbar-right');

menu()->render('navbar', \Akaunting\Menu\Presenters\Bootstrap3\NavPills::class);
```

### The List of Available Menu Presenter Class

<div class="table-responsive">
    <table class="table table-striped">
        <thead>
            <tr>
                <th>Style name</th>
                <th>Presenter class</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>bs3-nav</td>
                <td>Akaunting\Menu\Presenters\Bootstrap3\Nav</td>
            </tr>
            <tr>
                <td>bs3-navbar</td>
                <td>Akaunting\Menu\Presenters\Bootstrap3\Navbar</td>
            </tr>
            <tr>
                <td>bs3-navbar-right</td>
                <td>Akaunting\Menu\Presenters\Bootstrap3\NavbarRight</td>
            </tr>
            <tr>
                <td>bs3-nav-pills</td>
                <td>Akaunting\Menu\Presenters\Bootstrap3\NavPills</td>
            </tr>
            <tr>
                <td>bs3-nav-tab</td>
                <td>Akaunting\Menu\Presenters\Bootstrap3\NavTab</td>
            </tr>
            <tr>
                <td>bs3-sidebar</td>
                <td>Akaunting\Menu\Presenters\Bootstrap3\Sidebar</td>
            </tr>
            <tr>
                <td>adminlte</td>
                <td>Akaunting\Menu\Presenters\Admin\Adminlte</td>
            </tr>
            <tr>
                <td>argon</td>
                <td>Akaunting\Menu\Presenters\Admin\Argon</td>
            </tr>
        </tbody>
    </table>
</div>

### Make A custom Presenter

You can create your own presenter classes. Make sure your presenter extends the `Akaunting\Menu\Presenters\Presenter` and `implements` the 'Akaunting\Menu\Presenters\PresenterInterface' interface.

For example, this is `zurb-top-bar` presenter. 

```php
use Akaunting\Menu\Presenters\Presenter;

class ZurbTopBar extends Presenter
{
	/**
	 * {@inheritdoc }
	 */
	public function getOpenTagWrapper()
	{
		return  PHP_EOL . '<section class="top-bar-section">' . PHP_EOL;
	}

	/**
	 * {@inheritdoc }
	 */
	public function getCloseTagWrapper()
	{
		return  PHP_EOL . '</section>' . PHP_EOL;
	}

	/**
	 * {@inheritdoc }
	 */
	public function getMenuWithoutDropdownWrapper($item)
	{
		return '<li' . $this->getActiveState($item).'><a href="' . $item->getUrl() . '">'.$item->getIcon() . ' ' . $item->title . '</a></li>';
	}

	/**
	 * {@inheritdoc }
	 */
	public function getActiveState($item)
	{
		return \Request::is($item->getRequest()) ? ' class="active"' : null;
	}

	/**
	 * {@inheritdoc }
	 */
	public function getDividerWrapper()
	{
		return '<li class="divider"></li>';
	}

	/**
	 * {@inheritdoc }
	 */
	public function getMenuWithDropDownWrapper($item)
	{
		return '<li class="has-dropdown">
		        <a href="#">
		         ' . $item->getIcon() . ' ' . $item->title . '
		        </a>
		        <ul class="dropdown">
		          ' . $this->getChildMenuItems($item) . '
		        </ul>
		      </li>' . PHP_EOL;
		;
	}
}

```
To use this custom presenter, you can use the `setPresenter` method.

```php
menu()->create('zurb-top-bar', function($menu) {
    $menu->setPresenter('ZurbTopBar');
});
```

### Register A New Menu Style

Menu style is like an alias to a presenter. You can register your style from your costum presenter in the configuration file in `config/menus.php`.

```php
return [

    'styles' => [

        // Boostrap 3
        'bs3-navbar' => \Akaunting\Menu\Presenters\Bootstrap3\Navbar::class,
        'bs3-navbar-right' => \Akaunting\Menu\Presenters\Bootstrap3\NavbarRight::class,
        'bs3-nav-pills' => \Akaunting\Menu\Presenters\Bootstrap3\NavPills::class,
        'bs3-nav-tab' => \Akaunting\Menu\Presenters\Bootstrap3\NavTab::class,
        'bs3-sidebar' => \Akaunting\Menu\Presenters\Bootstrap3\Sidebar::class,
        'bs3-navmenu' => \Akaunting\Menu\Presenters\Bootstrap3\Nav::class,

        // Zurb
        'zurbmenu' => \Akaunting\Menu\Presenters\Foundation\Zurb::class,

        // Admin
        'adminlte' => \Akaunting\Menu\Presenters\Admin\Adminlte::class,
        'argon' => \Akaunting\Menu\Presenters\Admin\Argon::class,
        'metronic-horizontal' => \Akaunting\Menu\Presenters\Admin\MetronicHorizontal::class,
        
    ],

    'ordering' => true,

];
```

Now, you can use a style like this.

```php
menu()->create('zurb-top-bar', function($menu) {
    $menu->style('zurb-top-bar');
});
```

## View Presenter

If you don't like to use presenter classes, you use view presenters instead. We can set which view to present the menus by calling `->setView()` method.

```
menu()->create('navbar', function($menu) {
    $menu->setView('menu::default');
});
```

### The List of Available View Presenter

<div class="table-responsive">
    <table class="table table-striped">
        <thead>
            <tr>
                <th>View name</th>
                <th>Menu style</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>menu::default</td>
                <td>Bootstrap Navbar (default)</td>
            </tr>
            <tr>
                <td>menu::navbar-left</td>
                <td>Bootstrap Navbar Left</td>
            </tr>
            <tr>
                <td>menu::navbar-right</td>
                <td>Bootstrap Navbar Right</td>
            </tr>
            <tr>
                <td>menu::nav-tabs</td>
                <td>Bootstrap Nav Tabs</td>
            </tr>
            <tr>
                <td>menus::nav-tabs-justified</td>
                <td>Bootstrap Nav Tabs Justified</td>
            </tr>
            <tr>
                <td>menu::nav-pills</td>
                <td>Bootstrap Nav Pills</td>
            </tr>
            <tr>
                <td>menu::nav-pills-stacked</td>
                <td>Bootstrap Nav Pills Stacked</td>
            </tr>
            <tr>
                <td>menu::nav-pills-justified</td>
                <td>Bootstrap Nav Pills Justified</td>
            </tr>
            <tr>
                <td>menu::menu</td>
                <td>Plain Menu</td>
            </tr>
        </tbody>
    </table>
</div>