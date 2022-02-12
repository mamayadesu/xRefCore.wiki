## Preparing PHPStorm to workshop
1. Download source xRefCore from master branch. We need only **_Core_** directory. This folder contains whole xRefCore API. We need this only for PHPStorm hints, not for application build. Replace this folder somewhere you want, for example, in `C:\Users\%YOUR USERNAME%\Documents\xRefCore\`
2. Create new PHPStorm Project. For example, name it _**MyFirstApp**_. By default, it will be created as `C:\Users\%YOUR USERNAME%\Documents\PHPStorm\MyFirstApp\` _(in this tutorial, we will call it **Project Dir**)_
3. Move to new created project and create a new one `MyFirstApp` directory. It will be looks like `C:\Users\%YOUR USERNAME%\Documents\PHPStorm\MyFirstApp\MyFirstApp` _(in this tutorial, we will call it **Project Code**)_. The second one will contain application configuration (`app.json`) and our code (`Program` directory)
4. Create a symlink to `C:\Users\%YOUR USERNAME%\Documents\xRefCore\Core`, using [this batch file](https://github.com/mamayadesu/xRefCoreCompiler/blob/main/link.cmd). Download (or copy-paste) _**link.cmd**_ and move it to your _Project Dir_ (it should be looks like `C:\Users\%YOUR USERNAME%\Documents\PHPStorm\MyFirstApp\link.cmd`). Replace in the last line path to your `C:\Users\%YOUR USERNAME%\Documents\xRefCore\Core`. Run batch file with Admin Permissions. If you do everything right, the symlink to _**Core**_ will be created successfuly.

## xRefCoreCompiler
5. Download the [latest xRefCoreCompiler release](https://github.com/mamayadesu/xRefCoreCompiler/releases/latest) and replace it to somewhere you want. In this tutorial, we will use `C:\Users\%YOUR USERNAME%\xRefCoreCompiler`. So now it looks like: `C:\Users\%YOUR USERNAME%\xRefCoreCompiler\xRefCoreCompiler.phar`
6. Download to your _Project Code_ [this batch file](https://github.com/mamayadesu/xRefCoreCompiler/blob/main/make.cmd) and replace path to your _**xRefCoreCompiler.phar**_. Now it looks like `C:\Users\%YOUR USERNAME%\Documents\PHPStorm\MyFirstApp\MyFirstApp\make.cmd`

## Coding
7. Now go to PHPStorm. Create in your _Project Code_ a new folder and call it `Program`, then create a new class `Main`, using namespace `Program`. It is the main class of application and runs on application start.
**ATTENTION!** It's highely recommended to use class and namespace names same as file and folder names!
8. Create a class constructor, which accepts array of arguments.
9. Let's print our green "Hello world"
```
<?php

namespace Program;

use IO\Console;
use Data\String\ForegroundColors;

class Main
{
    public function __construct(array $args)
    {
        Console::WriteLine("Hello world!", ForegroundColors::GREEN);
        
        Console::WriteLine("Press ENTER to close");
        Console::ReadLine();
    }
}
```
Full API Documentation you can find [here](http://xrefcore.ru) or in `Documentation` folder of this repository.

_Notice!_ All classes in application loads automatically before `Main` class initialized.

## Building application
10. We've created `main.cmd` in our _Project Code_ recently. Now run it.
11. Fill application info. Required PHP-version (minimal is `7.4`), Application name (for example MyFirstApp), application version, application author, application description and namespaces (one of them is `Program`, but don't input this, it it main namespace and loads automatically).
For example, if you have in Project Code not only `Program`, but any another folders which are using by application, you should specify it. Print folder names on each line. To stop writing, print `#stop` on new line.
12. xRefCoreCompiler will build your application and it will be saved as `C:\Users\%YOUR USERNAME%\Documents\PHPStorm\MyFirstApp\MyFirstApp\MyFirstApp.phar`

**Good luck!**