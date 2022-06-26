**Important note! Please, set `declare(ticks=1);` in start of file**

At first you have to import required classes:
```
use Scheduler\AsyncTask;
use Scheduler\IAsyncTaskParameters;
```

The first one is class of realization of asynchronous task. The second one is interface for creating classes, which contains your parameters.
<hr>

It will be enough to initialize `AsyncTask` to create asynchronous task. The constructor has the next signature:
```
public __construct(object $MyThis, int $Interval, bool $RunOnce, callable $TaskCallback[, IAsyncTaskParameters|null $Parameters = null ])
```

1. `object $MyThis` callback-function which will be passed 4th parameter will be executed in context of this object<br><br>
2. `int $Interval` execuction interval in milliseconds. 1 second = 1000 millisecond<br><br>
3. `bool $RunOnce` if you set `true`, the callback will be executed only once. It's like Javascript's `setTimeout`<br><br>
4. `callback $TaskCallback` your callback-function which will be executed asynchronously.<br>Function accepts two parameters `(AsyncTask $task, IAsyncTaskParameters $parameters)`<br>Function returns void.<br>The first parameter is object of your asynchronous task, the second is object which contains your parameters.<br>Callback can be passed as anonymous function or array-link to existing method.<br><br>
5. `IAsyncTaskParameters $Parameters` object which contains your parameter and can be gotten in your callback-function. Optional. If you don't set this parameter, `Scheduler\NoAsyncTaskParametes` will be sent to your callback, which also implemented `IAsyncTaskParameters`.

<hr>

1st example:
```
$task = new AsyncTask($this, 1000, false, function(AsyncTask $myTask, IAsyncTaskParameters $params) : void
{
    Console::WriteLine("foo bar");
});
```
In this example anonymous callback-function is using, which prints "foo bar" to screen. The callback-function is executing every 1 second.<br><br>

2nd example:
```
$task = new AsyncTask($this, 20000, true, [$this, "MyMethod"]);
```
In this example asynchronous task will execute `MyMethod` after 20 second when `AsyncTask` initialized. If PHP had a little more of its syntactic capabilities, you could write like this:
```
$task = new AsyncTask($this, 20000, true, $this->MyMethod);
```

<hr>

List of `AsyncTask` methods could be found here: https://xrefcore.ru/classes/Scheduler-AsyncTask.html

As a good example you can check example of usage xRefCore HTTP-server. This example also uses asynchronous task to handle requests in one time: https://github.com/mamayadesu/xRefCore_HttpServerExample/tree/main/src/Program