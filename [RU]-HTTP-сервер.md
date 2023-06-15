<h1>Введение</h1>
<p>xRefCore имеет встроенный, чистый веб-сервер. Все запросы клиентов обрабатываются в одном потоке. Веб-сервер может работать как в синхронном, так и асинхронном режимах.</p>
<p>Сперва импортируем необходимые классы:</p>

```php
use HttpServer\Server;
use HttpServer\Request;
use HttpServer\Response;
use HttpServer\ServerEvents;
```

<p>Первый класс отвечает за сам веб-сервер. Второй содержит в себе информацию о полученном запросе, такие как IP-адрес клиента и заголовки. Третий класс нужен для установки заголовок ответа и тела страницы. Конструкторы второго и третьего классов вам не нужны. Веб-сервер сгенерирует объекты автоматически.</p>
<p>Теперь взглянем на конструктор класса <code>Server</code>.</p>

```php
public __construct([string $address = "0.0.0.0" ][, int $port = 8080 ])
```

<p>Здесь совершенно ничего сложного нет. Параметр <code>$address</code> передаёт адрес, который будет слушать сервер, параметр <code>$port</code> передаёт порт сервера.</p>
<p><b>Замечание.</b> <i>HTTP-сервер на текущей версии НЕ поддерживает HTTPS и загрузку файлов на сервер.</i>
<h1>События</h1>
<p>HTTP-сервер имеет четыре события:</p>

* <b>ServerEvents::Start</b> - HTTP-сервер запущен
* <b>ServerEvents::Request</b> - поступление нового запроса
* <b>ServerEvents::Shutdown</b> - HTTP-сервер завершил свою работу
* <b>ServerEvents::Throwable</b> - во время выполнения запроса было выброшено исключение

Каждое событие имеет свой callback и свой набор параметров
<h2>Start</h2>

```php
function(Server $server) : void
```

Параметр <code>$server</code> содержит объект данного HTTP-сервера

<h2>Request</h2>

```php
function(Request $request, Response $response, Server $server) : void
```

В callback данного события и будут обрабатываться абсолютно все входящие запросы.

<h2>Shutdown</h2>

```php
function(Server $server) : void
```

Параметр <code>$server</code> содержит объект данного HTTP-сервера

<h2>throwable</h2>

```php
function(Request $request, Response $response, \Throwable $throwable, Server $server) : void
```
<hr>
<p>Все события регистрируются с помощью следующего метода:</p>

```php
public On(ServerEvents $eventName, callable $callback) : void
```

* <code>$eventName</code> регистрируемое событие
* <code>$callback</code> содержит анонимную функцию

<p>Учтите, что к одному событию можно привязать только один callback.</p>

<h1>Запуск сервера</h1>
<p>Для запуска сервера используется следующий метод класса <code>Server</code>.</p>

```php
public Start([bool $async = false ]) : void
```

* <code>$async</code> отвечает за то, будет ли сервер работать в асинхронном режиме

<p>Отличие синхронного от асинхронного заключается в том, что запуск метода <code>Start()</code> в случае с асинхронном режимом никак не будет препятствовать дальнейшему выполнению программы и будет запущен в фоновом режиме, в то время как в синхронном режиме метод будет блокировать дальнейшее выполнение программы до тех пор, пока веб-сервер запущен.</p>

<h1>Пример</h1>
Напишем простой сайт с пару страницами.

```php
<?php
declare(ticks = 1);

namespace Program;

use HttpServer\Server;
use HttpServer\Request;
use HttpServer\Response;
use HttpServer\ServerEvents;
use IO\Console;

class Main
{
    private Server $server;
    public function __construct(array $args)
    {
        $this->server = new Server("127.0.0.1", 80);
        $this->server->On(ServerEvents::Start, function(Server $server) : void
        {
            Console::WriteLine("Сервер запущен!");
        });

        $this->server->On(ServerEvents::Request, function(Request $request, Response $response, Server $server) : void
        {
            Console::WriteLine("Запрос от " . $request->RemoteAddress . ":" . $request->RemotePort . " ::: " . $request->RequestUri);
            $open = "<html><head><meta charset='utf-8'></head><body>";
            $close = "</html></body>";
            $response->Status(200);
            if ($request->RequestUri == "/")
            {
                $response->End($open . "<h1>Добро пожаловать!</h1>" . $close);
            }
            else if ($request->RequestUri == "/contacts")
            {
                $response->PrintBody($open);
                $response->PrintBody("Мой E-Mail: <a href='mailto:admin@xrefcore.ru'>admin@xrefcore.ru</a>");
                $response->PrintBody($close);
                $response->End();
            }
            else if ($request->RequestUri == "/time")
            {
                $response->End($open . "Текущее время: " . date("d.m.Y H:i:s", time()) . $close);
            }
            else if ($request->RequestUri == "/cookie")
            {
                $response->SetCookie("foo", "bar", time() + 3600);
                $response->PrintBody($open . "Ваши Cookies:<br>");
                foreach ($request->Cookie as $name => $value)
                {
                    $response->PrintBody("<b>" . $name . "</b> => <i>" . $value . "</i><br>");
                }
                $response->End($close);
            }
            else if ($request->RequestUri == "/stop")
            {
                $response->End($open . "Веб-сервер остановлен" . $close);
                $this->server->Shutdown();
            }
            else
            {
                $response->Status(404);
                $response->End($open . "404! Страница не найдена." . $close);
            }
        });
        $this->server->Start();
    }
}
```

<p>Обратите внимание, что где-то используется <code>PrintBody()</code>, а где-то - <code>End()</code>. Эти два метода отличаются тем, что первый только отправляет тело страницы клиенту, а второй ещё и закрывает соединение с клиентом.</p>
<p>Здесь также был приведён пример пример с Cookies. Сигнатура метода <code>SetCookie()</code> класса <code>Response</code> аналогична сигнатуре стандартной PHP-функции <code>setcookie()</code>

Наше приложение будет иметь несколько страниц:
* [http://127.0.0.1/contacts](http://127.0.0.1/contacts)
* [http://127.0.0.1/time](http://127.0.0.1/time)
* [http://127.0.0.1/cookie](http://127.0.0.1/cookie)
* [http://127.0.0.1/stop](http://127.0.0.1/stop)

<h1>На заметку</h1>

* Методы <code>SetCookie()</code>, <code>Status()</code>, <code>Header()</code> и <code>PrintHeaders()</code> можно вызвать только до начала отправки тела страницы. В противном случае будет выброшено исключение <code>HttpServer\Exceptions\HeadersSentException</code>.
* В синхронном режиме HTTP-сервер никак не препятствует выполнению асинхронных задач приложения.
* Не забывайте, что оператор <code>echo</code> здесь работать не будет.
* Помните, что любые изменения в работе приложения коснутся обработки запросов всех клиентов, а не только одного текущего, поскольку веб-сервер обрабатывает все запросы в одном и том же потоке.
* Более подробный пример можно посмотреть [здесь](https://github.com/mamayadesu/xRefCore_HttpServerExample/blob/main/src/Program/Main.php).