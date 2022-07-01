### Introduction
In this example, we will look at creating a simple interactive menu.

![](https://raw.githubusercontent.com/mamayadesu/xRefCore_MenuExample2/main/Sample.png)

At the first you have to import nessesary classes:
```php
// constructs and render menu
use CliForms\MenuBox\MenuBox;

// enumeration of types of movement between MenuBox items.
// There are only two of them - a menu using keys to move between elements and entering the element number
use CliForms\MenuBox\MenuBoxTypes;

// enumeration of options for numbering MenuBox elements.
// This can be a numeric enumeration of items (1, 2, 3...) or symbolic numbering (asterisks, arrows, etc.)
use CliForms\RowHeaderType;

// Using to create MenuBox items
use CliForms\MenuBox\MenuBoxItem;
```
<br><br>
As you already understood, another class is used to add MenuBox items. This allows you to set specific parameters for each item.
Now let's check the signature of the `MenuBox` constructor
```php
public __construct(string $title, object $mythis[, MenuBoxTypes $menuBoxType = MenuBoxTypes::InputItemNumberType ])
```
* `string $title` MenuBox header. In the screenshot above, it is marked in blue.
* `object $mythis` here you have to pass an object in the context of which the callback functions of the menu items will be executed. It could be $this
* `MenuBoxTypes $menuBoxType` option to select a menu item. By default, the menu option selection type is set by input. But in this example, we will analyze the option of moving between elements by pressing keys.
<hr>

### Example of menu constructing
Creating an instance of MenuBox
```php
// header has "========== Hello World ==========".
// We're using the same class for callback functions
// Item selection type - using keys
$menu = new MenuBox("========== Hello World ==========", $this, MenuBoxTypes::KeyPressType);
```

Optionally, set the description of the menu under the header. In the screenshot above, it is marked in orange.
```php
$menu->SetDescription("Nice kick, bro. Awesome walls!");
```

Now we should add some menu items. For this, the `MenuBoxItem` class is used, which has the next signature:
```php
public __construct(string $name[, callable|null $callback = null ])
```

* `string $name` item title
* `callable $callback` the function to be executed when the item is selected

Let's create and add four items + a "zero" element. The first three items write text to the console, the fourth - changes the selected item to the second one. The zero item closes the menu.

```php
$menu->
    AddItem((new MenuBoxItem("test", function(MenuBox $menu)
    {
        $menu->ResultOutputLine("Oh, hello!");
    })))->

    AddItem((new MenuBoxItem("foo bar", function(MenuBox $menu)
    {
        $menu->ResultOutputLine("Nothing here");
    })))->

    AddItem((new MenuBoxItem("Third item", function(MenuBox $menu)
    {
        $menu->ResultOutputLine("MenuBox");
        $menu->ResultOutputLine("is");
        $menu->ResultOutputLine("awesome");
    })))->

    AddItem((new MenuBoxItem("Move me to second item", function(MenuBox $menu)
    {
        $menu->SetSelectedItemNumber(2);
    })))->

    SetZeroItem((new MenuBoxItem("Close Menu", function(MenuBox $menu)
    {
        $menu->Close();
    })));
```
Note that instead of the usual `Console::WriteLine()` to output text to the console, `MenuBox->ResultOutputLine()` is used. This is due to the fact that in the normal output of text to the console after switching to another item, the printed text would immediately disappear.

It is possible to add events in the MenuBox. There are only four of them: the item is clicked; menu opened; menu closed; the selected item has been changed. The callback function of each only accepts `MenuBox $menu` - the current menu. As an example, let's make it so that the screen always shows the number of the selected item. To do this, use the MenuBox class property `callable $SelectedItemChangedEvent`
```php
$menu->ClickedEvent = function(MenuBox $menu) : void
{
    $menu->ClearResultOutput();
    $menu->ResultOutputLine("You selected item №" . $menu->GetSelectedItemNumber());
};
```

Now we can render the built menu using the appropriate method:
```php
$menu->Render();
```

**Note** _The colors you saw in the screenshot are the standard MenuBox colors. You can customize them however you like. To do this, check out the full list of methods on https://xrefcore.ru/classes/CliForms-MenuBox-MenuBox.html_

**Attention! The functionality that is presented at the moment is not the last one. xRefCore is constantly updated and new features are often added to it. In the next update, we plan to add even more functionality, including for MenuBox!**