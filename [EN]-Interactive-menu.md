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
use CliForms\Common\RowHeaderType;

// Using to create MenuBox items
use CliForms\MenuBox\MenuBoxItem;
```
<br><br>
As you already understood, another class is used to add MenuBox items. This allows you to set specific parameters for each item.
Now let's check the signature of the `MenuBox` constructor
```php
public __construct(string $title, object $mythis[, MenuBoxTypes $menuBoxType = MenuBoxTypes::KeyPressType ])
```
* `string $title` MenuBox header. In the screenshot above, it is marked in blue.
* `object $mythis` here you have to pass an object in the context of which the callback functions of the menu items will be executed. It could be $this
* `MenuBoxTypes $menuBoxType` option to select a menu item. By default, the menu option selection type is set by input. So we'll check this MenuBox type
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
public __construct(string $name, string $hint[, callable|null $callback = null ])
```

* `string $name` item title
* `string $hint` this text displays when you select this item
* `callable $callback` the function to be executed when the item is clicked

Let's create and add four items + a "zero" element. The first three items write text to the console, the fourth - changes the selected item to the second one. The zero item closes the menu.

```php
$menu->
    AddItem((new MenuBoxItem("test", "Prints 'hello'", function(ItemClickedEvent $event) : void
    {
        $event->MenuBox->ResultOutputLine("Oh, hello!");
    })))->

    AddItem((new MenuBoxItem("foo bar", "", function(ItemClickedEvent $event) : void
    {
        $event->MenuBox->ResultOutputLine("Nothing here");
    })))->

    AddItem((new MenuBoxItem("Third item", "", function(ItemClickedEvent $event) : void
    {
        $event->MenuBox->ResultOutputLine("MenuBox");
        $event->MenuBox->ResultOutputLine("is");
        $event->MenuBox->ResultOutputLine("awesome");
    })))->

    AddItem((new MenuBoxItem("Move me to second item", "If you press me, you will be moved to second item", function(ItemClickedEvent $event) : void
    {
        $event->MenuBox->SetSelectedItemNumber(2);
    })))->

    SetZeroItem((new MenuBoxItem("Close Menu", "Closes menu", function(ItemClickedEvent $event) : void
    {
        $event->MenuBox->Close();
    })));
```
As you can see we add event handler which uses `ItemClickedEvent`. This class describes a click event on an element. Don't forget to import it at the beginning of the file too:
```php
use CliForms\MenuBox\Events\ItemClickedEvent;
```

Note that instead of the usual `Console::WriteLine()` to output text to the console, `MenuBox->ResultOutputLine()` is used. This is due to the fact that in the normal output of text to the console after switching to another item, the printed text would immediately disappear.

It is possible to add events in the MenuBox. There are only four of them: the keyboard's key pressed; menu opened; menu closed; the selected item has been changed. The callback function of each of them takes the corresponding class that describes the triggered event. Their list can be found here: https://xrefcore.ru/namespaces/cliforms-menubox-events.html . As an example, let's make it so that the screen always shows the number of the selected item. To do this, use the MenuBox class property `callable $SelectedItemChangedEvent`
```php
$menu->SelectedItemChanged = function(SelectedItemChangedEvent $event) : void
{
    $menu = $event->MenuBox;
    $menu->ClearResultOutput();
    $menu->ResultOutputLine("You selected item №" . $menu->GetSelectedItemNumber());
};
```
And you need to import a class that describes the event of changing the selected menu item:
```php
use CliForms\MenuBox\Events\SelectedItemChangedEvent;
```

Now we can render the built menu using the appropriate method:
```php
$menu->Render();
```
And here you menu opened!

**Note** _The colors you saw in the screenshot are the standard MenuBox colors. You can create your own class, inherit the required one and replace its parameters._

**Attention! This example shows only a small part of the functionality. You can see a more detailed MenuBox example here: https://github.com/mamayadesu/xRefCore_MenuExample2/blob/main/src/Program/Main.php**