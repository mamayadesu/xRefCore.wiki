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

* `object $MyThis` в контексте этого объекта будет выполняться callback-функция, которую вы передадите четвёртым параметром
* `int $Interval` интервал выполнения задачи в миллисекундах. 1 секунда = 1000 миллисекунд
* `bool $RunOnce` если установить `true`, задача будет выполнена один раз. Подобно `setTimeout` в Javascript
* `callback $TaskCallback` ваша callback-функция, которая будет запускаться асинхронно.<br>Функция принимает два параметра `(AsyncTask $task, IAsyncTaskParameters $parameters)`<br>Функция ничего не возвращает.<br>Первый параметр - объект вашей асинхронной задачи, второй - список параметров, который вы передадите пятым параметром.<br>Обратите внимание, что callback может быть передан двумя способами. Это может быть анонимная функция либо массив-указатель на существующий метод.
* `IAsyncTaskParameters $Parameters` объект с параметрами, которые вы сможете получить в асинхронной задаче. Необязательный параметр. Если вы его не укажете, то в вашу callback-функцию автоматически будет передаваться экземпляр класса `Scheduler\NoAsyncTaskParametes`, который также использует интерфейс `IAsyncTaskParameters`.

<hr>

**Пример 1:**
```php
$task = new AsyncTask($this, 1000, false, function(AsyncTask $myTask, IAsyncTaskParameters $params) : void
{
    Console::WriteLine("foo bar");
});
```
В этом примере используется анонимная callback-функция, которая выводит на экран "foo bar". Задача будет выполнять эту callback-функцию каждую секунду.<br><br>

**Пример 2:**
```php
$task = new AsyncTask($this, 20000, true, [$this, "MyMethod"]);
```
В этом примере задача вызовет метод `MyMethod` через 20 секунд спустя инициализации `AsyncTask`. Имел бы PHP чуть больше своих синтаксических возможностей, можно было бы написать так:
```php
$task = new AsyncTask($this, 20000, true, $this->MyMethod);
```
<br>

**Пример 3:**
```php
<?php
declare(ticks = 1);

namespace Program;

use Application\Application;
use IO\Console;
use Scheduler\AsyncTask;
use Scheduler\IAsyncTaskParameters;

class Main
{
    private int $counter = 3;

    public function __construct(array $args)
    {
        new AsyncTask($this, 1000, false, function(AsyncTask $task, IAsyncTaskParameters $parameters) : void
        {
            if ($this->counter == 0)
            {
                Console::WriteLine("Время вышло");
                exit;
            }
            Console::WriteLine("Приложение закроется через " . $this->counter);
            $this->counter--;
        });

        for ($i = 1; $i > 0; $i++)
        {
            Console::WriteLine("Число: " . $i);
            Application::Wait(250);
        }
    }
}
```
Результат выполнения:
```
Число: 1
Число: 2
Число: 3
Число: 4
Приложение закроется через 3
Число: 5
Число: 6
Число: 7
Число: 8
Приложение закроется через 2
Число: 9
Число: 10
Число: 11
Число: 12
Приложение закроется через 1
Число: 13
Число: 14
Число: 15
Число: 16
Время вышло
```
<hr>

Список всех методов `AsyncTask` можно посмотреть здесь: https://xrefcore.ru/ru/docs/classes/Scheduler-AsyncTask.html

В качестве наглядного примера, вы можете посмотреть простой пример использования HTTP-сервера xRefCore, в котором используются асинхронные задачи для работы с большим количеством людей: https://github.com/mamayadesu/xRefCore_HttpServerExample/tree/main/src/Program
<hr>

## На заметку:
* `Console::ReadLine()` и `Console::ReadKey()` не блокируют работу асинхронных задач. Однако, эти методы блокируют работу всего остального кода, если они запущены в асинхронной задаче
* Асинхронные задачи **не являются многопоточностью**. Асинхронные задачи выполняются в одном потоке
* Рекомендуется не запускать программный код в асинхронных задачах, выполнение которых занимает продолжительное время. Если вам нужно параллельное выполнение, используйте https://xrefcore.ru/ru/docs/namespaces/threading.html либо разбивайте выполнение кода на итерации
* Поскольку асинхронные задачи запускаются в одном потоке, вы можете без труда контролировать объекты основного кода
* Для корректной работы асинхронных задач рекомендуется после тега `<?php` сразу проставлять `declare(ticks=1);`
* Обработчики Ctrl+C и других комбинаций прерывают работу асинхронных задач. Это значит, что если такой обработчик запущен, до конца его выполнения асинхронные задачи работать не будут