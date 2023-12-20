**Important note! Please, set `declare(ticks=1);` in start of file**

At first you have to import required classes:
```php
use Scheduler\AsyncTask;
use Scheduler\IAsyncTaskParameters;
```

The first one is class of realization of asynchronous task. The second one is interface for creating classes, which contains your parameters.
<hr>

It will be enough to initialize `AsyncTask` to create asynchronous task. The constructor has the next signature:
```php
public __construct(object $MyThis, int $Interval, bool $RunOnce, callable $TaskCallback[, IAsyncTaskParameters|null $Parameters = null ])
```

* `object $MyThis` callback-function will be executed in context of this object
* `int $Interval` execuction interval in milliseconds. 1 second = 1000 millisecond
* `bool $RunOnce` if you set `true`, the callback will be executed only once. It's like Javascript's `setTimeout`
* `callback $TaskCallback` your callback-function which will be executed asynchronously.<br>Function accepts two parameters `(AsyncTask $task, IAsyncTaskParameters $parameters)`<br>Function returns void.<br>The first parameter is object of your asynchronous task, the second is object which contains your parameters.<br>Callback can be passed as anonymous function or array-link to existing method.
* `IAsyncTaskParameters $Parameters` object which contains your parameter and can be gotten in your callback-function. Optional. If you don't set this parameter, `Scheduler\NoAsyncTaskParametes` will be sent to your callback, which also implemented `IAsyncTaskParameters`.

<hr>

**1st example:**
```php
$task = new AsyncTask($this, 1000, false, function(AsyncTask $myTask, IAsyncTaskParameters $params) : void
{
    Console::WriteLine("foo bar");
});
```
In this example anonymous callback-function is using, which prints "foo bar" to screen. The callback-function is executing every 1 second.<br><br>

**2nd example:**
```php
$task = new AsyncTask($this, 20000, true, [$this, "MyMethod"]);
```
In this example asynchronous task will execute `MyMethod` after 20 second when `AsyncTask` initialized. If PHP had a little more of its syntactic capabilities, you could write like this:
```php
$task = new AsyncTask($this, 20000, true, $this->MyMethod);
```
<br>

**3rd example**:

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
                Console::WriteLine("Time is over");
                exit;
            }
            Console::WriteLine("Application will be closed in " . $this->counter);
            $this->counter--;
        });

        for ($i = 1; $i > 0; $i++)
        {
            Console::WriteLine("Counter: " . $i);
            Application::Wait(250);
        }
    }
}
```
Result:
```
Counter: 1
Counter: 2
Counter: 3
Counter: 4
Application will be closed in 3
Counter: 5
Counter: 6
Counter: 7
Counter: 8
Application will be closed in 2
Counter: 9
Counter: 10
Counter: 11
Counter: 12
Application will be closed in 1
Counter: 13
Counter: 14
Counter: 15
Counter: 16
Time is over
```

<hr>

List of `AsyncTask` methods could be found here: https://xrefcore.ru/docs/classes/Scheduler-AsyncTask.html

As a good example you can check example of usage xRefCore HTTP-server. This example also uses asynchronous tasks to handle requests in one time: https://github.com/mamayadesu/xRefCore_HttpServerExample/tree/main/src/Program
<hr>

## Notes:
* `Console::ReadLine()` and `Console::ReadKey()` do not block asynchronous tasks. However, these methods block all other code if they are run in an asynchronous task.
* Asynchronous tasks are **not multi-threads**. Asynchronous tasks run on the same thread
* We recommend that you do not run code in asynchronous tasks that take a long time to execute. If you need parallel execution, use https://xrefcore.ru/docs/namespaces/threading.html or split code execution into iterations
* Since asynchronous tasks run on the same thread, you can easily control the main code objects
* For the correct operation of asynchronous tasks, it is recommended to immediately put `declare(ticks=1)` after the `<?php` tag
* Handlers for Ctrl+C and other hotkeys interrupt asynchronous tasks. This means that if such a handler is running, asynchronous tasks will not work until the end of its execution.