<h1>Introduction</h1>
<p>xRefCore has a built-in, clean web server. All client requests are processed in one thread. The web server can work both in synchronous and asynchronous modes.</p>
<p>First, import the required classes:</p>

```php
use HttpServer\Server;
use HttpServer\Request;
use HttpServer\Response;
use HttpServer\ServerEvents
```

<p>The first class is responsible for the web server itself. The second contains information about the received request, such as the client's IP address and headers. The third class is needed to set the response header and page body. You don't need the second and third class constructors. The web server will generate the objects automatically.</p>
<p>Now take a look at the <code>Server</code> class constructor.</p>

```php
public __construct([string $address = "0.0.0.0" ][, int $port = 8080 ])
```

<p>There is absolutely nothing complicated here. The <code>$address</code> parameter passes the address that the server will listen on, the <code>$port</code> parameter passes the server port.</p>
<p><b>Warning!</b> <i>The current version of the HTTP server does NOT support HTTPS and uploading files to the server.</i>
<h1>Events</h1>
<p>HTTP server has four events:</p>

* <b>ServerEvents::Start</b> - HTTP-server started
* <b>ServerEvents::Request</b> - a new request received
* <b>ServerEvents::Shutdown</b> - HTTP-server stopped
* <b>ServerEvents::Throwable</b> - uncaught exception while handling request

Each event has its own callback and its own set of parameters
<h2>Start</h2>

```php
function(Server $server) : void
```

The <code>$server</code> parameter contains the given HTTP server object

<h2>Request</h2>

```php
function(Request $request, Response $response, Server $server) : void
```

In the callback of this event, absolutely all incoming requests will be processed.

<h2>Shutdown</h2>

```php
function(Server $server) : void
```

The <code>$server</code> parameter contains the given HTTP server object

<h2>Throwable</h2>

```php
function(Request $request, Response $response, \Throwable $throwable, Server $server) : void
```
<hr>
<p>All events are registered using the following method:</p>

```php
public On(ServerEvents $eventName, callable $callback) : void
```

* <code>$eventName</code> The registered event
* <code>$callback</code> contains an anonymous function

<p>Please note that only one callback can be attached to event.</p>

<h1>Launching the server</h1>
<p>The following method of the <code>Server</code> class is used to start the server.</p>

```php
public Start([bool $async = false ]) : void
```

* <code>$async</code> is responsible for whether the server will work in asynchronous mode

<p>The difference between synchronous and asynchronous is that the launch of the <code>Start()</code> method in the case of asynchronous mode will not interfere with the further execution of the program and will be launched in the background, while in synchronous mode the method will block further execution of the program as long as the web server is running.</p>

<h1>Example</h1>
Let's write a simple website with a couple of pages.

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
            Console::WriteLine("Server started!");
        });

        $this->server->On(ServerEvents::Request, function(Request $request, Response $response) : void
        {
            Console::WriteLine("Request from " . $request->RemoteAddress . ":" . $request->RemotePort . " ::: " . $request->RequestUri);
            $open = "<html><head><meta charset='utf-8'></head><body>";
            $close = "</html></body>";
            $response->Status(200);
            if ($request->RequestUri == "/")
            {
                $response->End($open . "<h1>Welcome!</h1>" . $close);
            }
            else if ($request->RequestUri == "/contacts")
            {
                $response->PrintBody($open);
                $response->PrintBody("My E-Mail: <a href='mailto:admin@xrefcore.ru'>admin@xrefcore.ru</a>");
                $response->PrintBody($close);
                $response->End();
            }
            else if ($request->RequestUri == "/time")
            {
                $response->End($open . "Server time: " . date("d.m.Y H:i:s", time()) . $close);
            }
            else if ($request->RequestUri == "/cookie")
            {
                $response->SetCookie("foo", "bar", time() + 3600);
                $response->PrintBody($open . "Your Cookies:<br>");
                foreach ($request->Cookie as $name => $value)
                {
                    $response->PrintBody("<b>" . $name . "</b> => <i>" . $value . "</i><br>");
                }
                $response->End($close);
            }
            else if ($request->RequestUri == "/stop")
            {
                $response->End($open . "Web-server stopped" . $close);
                $this->server->Shutdown();
            }
            else
            {
                $response->Status(404);
                $response->End($open . "404! Page not found." . $close);
            }
        });
        $this->server->Start();
    }
}
```

<p>Note that some use <code>PrintBody()</code> and some use <code>End()</code>. These two methods differ in that the first one only sends the page body to the client, and the second one also closes the connection with the client.</p>
<p>An example with Cookies was also given here. The signature of the <code>SetCookie()</code> method of the <code>Response</code> class is similar to the signature of the standard PHP function <code>setcookie()</code>

Our application will have several pages:
* [http://127.0.0.1/contacts](http://127.0.0.1/contacts)
* [http://127.0.0.1/time](http://127.0.0.1/time)
* [http://127.0.0.1/cookie](http://127.0.0.1/cookie)
* [http://127.0.0.1/stop](http://127.0.0.1/stop)

<h1>Trivia</h1>

* The methods <code>SetCookie()</code>, <code>Status()</code>, <code>Header()</code> and <code>PrintHeaders()</code> can only be called before sending the body of the page. Otherwise, <code>HttpServer\Exceptions\HeadersSentException</code> will be thrown.
* In synchronous mode, the HTTP server does not interfere with the execution of asynchronous application tasks in any way.
* Do not forget that the <code>echo</code> operator will not work here.
* Remember that any changes to the application will affect the processing of requests from all clients, and not just one current one, since the web server processes all requests on the same thread.
* A more detailed example can be found [here](https://github.com/mamayadesu/xRefCore_HttpServerExample/blob/main/src/Program/Main.php).