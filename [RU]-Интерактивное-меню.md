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
use CliForms\Common\RowHeaderType;

// Класс для создания элемента меню
use CliForms\MenuBox\MenuBoxItem;
```
<br><br>
Как вы уже поняли, для добавления элементов MenuBox используется отдельный класс. Это позволяет задать определённые параметры для каждого класса.
Теперь разберём сигнатуру конструктора `MenuBox`
```php
public __construct(string $title, object $mythis[, MenuBoxTypes $menuBoxType = MenuBoxTypes::KeyPressType])
```
* `string $title` заголовок MenuBox. На скриншоте выше он обозначен голубым цветом
* `object $mythis` здесь вы должны передать объект, в контексте которого будут выполняться callback-функции элементов меню. Это может быть $this
* `MenuBoxTypes $menuBoxType` вариант выбора элемента меню. По умолчанию установлен тип выбора варианта меню путём использования стрелок на клавиатуре. Его мы и рассмотрим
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
public __construct(string $name, string $hint[, callable|null $callback = null ])
```

* `string $name` название элемента, который будет отображён в меню
* `string $hint` этот текст будет всплывать при наведении на текущий элемент
* `callable $callback` функция, которая будет выполняться при выборе данного элемента

Создадим и добавим четыре элемента + "нулевой" элемент. Первые три элемента пишут текст в консоль, четвёртый - меняет выбранный элемент на второй. Нулевой элемент закрывает меню.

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
Как видите, мы добавляем обработчики событий, которые используют класс `ItemClickedEvent`. Данный класс описывает событие клика на тот или иной элемент. Не забудьте его тоже подключить в начале файла:
```php
use CliForms\MenuBox\Events\ItemClickedEvent;
```

Обратите внимание, что для вывода текста в консоль вместо обычного `Console::WriteLine()` используется `MenuBox->ResultOutputLine()`. Это связано с тем, что при обычном выводе текста в консоль после переключения на другой элемент, напечатанный текст сразу бы исчез.

В MenuBox возможно добавить определённые события. Их всего четыре: нажата клавиша на клавиатуре; меню открылось; меню закрылось; изменён выбранный элемент. Callback-функция каждого из них принимает соответствующий класс, описывающий данное событие. Их список можно посмотреть здесь: https://xrefcore.ru/namespaces/cliforms-menubox-events.html . В качестве примера сделаем так, чтобы на экране всегда показывало номер выбранного элемента. Для этого используем свойство класса MenuBox `callable $SelectedItemChangedEvent`
```php
$menu->SelectedItemChanged = function(SelectedItemChangedEvent $event) : void
{
    $menu = $event->MenuBox;
    $menu->ClearResultOutput();
    $menu->ResultOutputLine("You selected item №" . $menu->GetSelectedItemNumber());
};
```

И необходимо подключить класс, описывающий событие смены выбранного элемента меню:
```php
use CliForms\MenuBox\Events\SelectedItemChangedEvent;
```

Теперь мы можем отрендерить построенное меню, используя соответствующий метод:
```php
$menu->Render();
```
И ваше меню загрузится!

**Замечание** _Цвета, которые вы увидели на скриншоте - это стандартные цвета MenuBox. Вы можете создать свой класс, наследовать нужный и заменить его параметры._

**Внимание! В этом примере представлен лишь малая часть функционала. Вы можете посмотреть более подробный пример использования MenuBox здесь: https://github.com/mamayadesu/xRefCore_MenuExample2/blob/main/src/Program/Main.php**