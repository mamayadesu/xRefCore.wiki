### Введение
В этом примере мы разберём создание просто интерактивного меню.

![](https://raw.githubusercontent.com/mamayadesu/xRefCore_MenuExample2/main/Sample.png)

Для начала импортируем все необходимые классы:
```php
// конструирует и рендерит меню
use CliForms\MenuBox\MenuBox;

// перечисление типов передвижения между элементами MenuBox.
// Их всего два - меню с использованием клавиш для перемещения между элементами и ввод номера элемента
use CliForms\MenuBox\MenuBoxTypes;

// перечисление вариантов нумераций элементов MenuBox.
// Это может быть порядковое перечисление элементов (1, 2, 3...) либо же символьная нумерация (звёздочки, стрелки и пр.)
use CliForms\RowHeaderType;

// Класс для создания элемента меню
use CliForms\MenuBox\MenuBoxItem;
```
<br><br>
Как вы уже поняли, для добавления элементов MenuBox используется отдельный класс. Это позволяет задать определённые параметры для каждого класса.
Теперь разберём сигнатуру конструктора `MenuBox`
```php
public __construct(string $title, object $mythis[, MenuBoxTypes $menuBoxType = MenuBoxTypes::InputItemNumberType ])
```
* `string $title` заголовок MenuBox. На скриншоте выше он обозначен голубым цветом
* `object $mythis` здесь вы должны передать объект, в контексте которого будут выполняться callback-функции элементов меню. Это может быть $this
* `MenuBoxTypes $menuBoxType` вариант выбора элемента меню. По умолчанию установлен тип выбора варианта меню путём ввода. Но в этом примере мы разберём вариант передвижения между элементами путём нажатия клавиш
<hr>

### Пример конструирования меню
Создадим экземпляр MenuBox
```php
// создаём меню с шапкой "========== Hello World ==========".
// Для callback-функций будет использоваться тот же самый класс.
// Тип выбора элемента - использование клавиш
$menu = new MenuBox("========== Hello World ==========", $this, MenuBoxTypes::KeyPressType);
```

По желанию зададим описание меню под шапкой. На скриншоте выше оно обозначено оранжевым цветом.
```php
$menu->SetDescription("Я сделяль!!1");
```

Теперь необходимо добавить несколько элементов меню. Для этого используется класс `MenuBoxItem`, который имеет следующую сигнатуру:
```php
public __construct(string $name[, callable|null $callback = null ])
```

* `string $name` название элемента, который будет отображён в меню
* `callable $callback` функция, которая будет выполнения при выборе данного элемента

Создадим и добавим четыре элемента + "нулевой" элемент. Первые три элемента пишут текст в консоль, четвёртый - меняет выбранный элемент на второй. Нулевой элемент закрывает меню.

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
Обратите внимание, что для вывода текста в консоль вместо обычного `Console::WriteLine()` используется `MenuBox->ResultOutputLine()`. Это связано с тем, что при обычном выводе текста в консоль после переключения на другой элемент, напечатанный текст сразу бы исчез.

В MenuBox возможно добавить определённые события. Их всего четыре: элемент выбран; меню открылось; меню закрылось; изменён выбранный элемент. Callback-функция каждого из них принимает только `MenuBox $menu` - текущее меню. В качестве примера сделаем так, чтобы на экране всегда показывало номер выбранного элемента. Для этого используем свойство класса MenuBox `callable $SelectedItemChangedEvent`
```php
$menu->ClickedEvent = function(MenuBox $menu) : void
{
    $menu->ClearResultOutput();
    $menu->ResultOutputLine("You selected item №" . $menu->GetSelectedItemNumber());
};
```

Теперь мы можем отрендерить построенное меню, используя соответствующий метод:
```php
$menu->Render();
```

**Замечание** _Цвета, которые вы увидели на скриншоте - это стандартные цвета MenuBox. Вы можете настроить их по своему усмотрению. Для этого ознакомьтесь с полным списком методов на https://xrefcore.ru/classes/CliForms-MenuBox-MenuBox.html_

**Внимание! Тот функционал, который представлен на данный момент, не является последним. xRefCore постоянно обновляется и в него часто добавляются новые фичи. В ближайшем обновлении в планах добавить ещё больше функционала, в том числе и для MenuBox!**