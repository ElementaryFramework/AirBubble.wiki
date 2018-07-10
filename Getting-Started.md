## Installation

AirBubble can be installed in your project through composer:

```bash
composer require elementaryframework/air-bubble
```

Once installed, you just have to use Bubble through the `\ElementaryFramework\AirBubble` namespace.

## Creating your first bubble...

### The template file

Bubble use a XML-like syntax to create and compile templates. A minimal bubble template will be:

```xml
<!DOCTYPE html>
<b:bubble xmlns:b="http://bubble.na2axl.tk/schema">
    <html lang="en">

        <head>
            <meta charset="UTF-8"/>
            <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
            <meta http-equiv="X-UA-Compatible" content="ie=edge"/>
            <title>Bubble Template Test</title>
        </head>

        <body>
            <b:text value="Hello, world!"/>
        </body>

    </html>
</b:bubble>
```

> **NOTE:** All your templates have to be wrapped in the **`<b:bubble/>`** tags, and the value of the b namespace is **http://bubble.na2axl.tk/schema**

Save this code in a file named `test.bubble` or whatever you want.

### The compiler

The AirBubble engine is written in PHP. So to compile the previously written file, you have to simply do:

```php
<?php

use \ElementaryFramework\AirBubble\AirBubble;

// Create a new instance of the compiler
$bubble = new AirBubble();

// Compiles the template file and write the output in another
$bubble->compileFile("test.bubble", "test.html");

// Compiles the template file and return the output as string
echo $bubble->renderFile("test.bubble");
```

And your done! Your compiled template can be stored in a file (**test.html**) or can be directly sent as response to the client. The compiled result of this example template will be:

```html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <meta http-equiv="X-UA-Compatible" content="ie=edge">
        <title>Bubble Template Test</title>
    </head>
    <body> Hello, world! </body>
</html>
```

## What next ?

* [Advanced Guide](https://github.com/ElementaryFramework/AirBubble/wiki/Advanced-Guide)
* Bubble's tags API
  * b:text
  * b:selectItems
  * b:dataTable
  * b:include
  * b:block
  * b:condition
  * b:for
  * b:foreach
