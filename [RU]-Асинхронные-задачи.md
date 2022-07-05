**Важное замечание! Рекомендуется в начале .php файла установить `declare(ticks=1);`**

Для начала, вам необходимо импортировать необходимые классы:
```php
use Scheduler\AsyncTask;
use Scheduler\IAsyncTaskParameters;
```

Первый класс - это класс реализации асинхронной задачи. Второй - это интерфейс для создания классов, передающих параметров в асинхронную задачу.
<hr>

Для того, чтобы создать задачу, достаточно будет инициализировать класс `AsyncTask`. Конструктор класса имеет следующую сигнатуру:
```php
public __construct(object $MyThis, int $Interval, bool $RunOnce, callable $TaskCallback[, IAsyncTaskParameters|null $Parameters = null ])
```

* `object $MyThis` в контексте этого объекта будет выполнятся callback-функция, которую вы передадите четвёртым параметром<br><br>
* `int $Interval` интервал выполнения задачи в миллисекундах. 1 секунда = 1000 миллисекунд<br><br>
* `bool $RunOnce` если установить `true`, задача будет выполнена один раз. Подобно `setTimeout` в Javascript<br><br>
* `callback $TaskCallback` ваша callback-функция, которая будет запускаться асинхронно.<br>Функция принимает два параметра `(AsyncTask $task, IAsyncTaskParameters $parameters)`<br>Функция ничего не возвращает.<br>Первый параметр - объект вашей асинхронной задачи, второй - список параметров, который вы передадите пятым параметром.<br>Обратите внимание, что callback может быть передан двумя способами. Это может быть анонимная функция либо массив-указатель на существующий метод.<br><br>
5. `IAsyncTaskParameters $Parameters` объект с параметрами, которые вы сможете получить в асинхронной задаче. Необязательный параметр. Если вы его не укажете, то в вашу callback-функцию автоматически будет передаваться экземпляр класса `Scheduler\NoAsyncTaskParametes`, который также использует интерфейс `IAsyncTaskParameters`.

<hr>

Пример 1:
```php
$task = new AsyncTask($this, 1000, false, function(AsyncTask $myTask, IAsyncTaskParameters $params) : void
{
    Console::WriteLine("foo bar");
});
```
В этом примере используется анонимная callback-функция, которая выводит на экран "foo bar". Задача будет выполнять эту callback-функцию каждую секунду.<br><br>

Пример 2:
```php
$task = new AsyncTask($this, 20000, true, [$this, "MyMethod"]);
```
В этом примере задача вызовет метод `MyMethod` через 20 секунд спустя инициализации `AsyncTask`. Имел бы PHP чуть больше своих синтаксических возможностей, можно было бы написать так:
```php
$task = new AsyncTask($this, 20000, true, $this->MyMethod);
```

<hr>

Список всех методов `AsyncTask` можно посмотреть здесь: https://xrefcore.ru/classes/Scheduler-AsyncTask.html

В качестве наглядного примера, вы можете посмотреть простой пример использования HTTP-сервера xRefCore, в котором используются асинхронные задачи для работы с большим количеством людей: https://github.com/mamayadesu/xRefCore_HttpServerExample/tree/main/src/Program