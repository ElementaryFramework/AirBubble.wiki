## Summary

- [Summary](#summary)
- [AirBubble configuration](#airbubble-configuration)
- [Data binding](#data-binding)
  - [Example of primitive type data binding](#example-of-primitive-type-data-binding)
  - [Example of data binding with data context](#example-of-data-binding-with-data-context)
- [Functions](#functions)
  - [Example](#example)
  - [Bubble functions list](#bubble-functions-list)
- [Functions context](#functions-context)
- [Conditions](#conditions)
- [Loops](#loops)
  - [`for` loop](#for-loop)
  - [`foreach` loop](#foreach-loop)
- [Data tables](#data-tables)
- Template parts (`include`)
- Abstract templates (`extends` and `block`)
- Tokens API

---

## AirBubble configuration

Before create bubbles, you can change the behavior of the compiler by changing values of the `AirBubbleConfig`urator. Theses values will be used by all instances of the compiler. There are some configuration values:

- `indentOutput`: Define if the compiled output have to be indented. Default value is **`true`**
- `templateBasePath`: The base path of templates. This is useful when creating abstract templates because the compiler search included templates from this path. Default value is **`./`**
- `templateExtension`: The extension to use when resolving template paths without extension. Default value is **`bubble`**
- `encoding`: The character encoding to use. Default value is **`utf-8`**

To configure AirBubble, you just have to create a new instance of the configurator, define values, and call the static method `\ElementaryFramework\AirBubble\AirBubble::setConfiguration()` with your config.

```php
<?php

use \ElementaryFramework\AirBubble\AirBubble;
use \ElementaryFramework\AirBubble\AirBubbleConfig;

// Create a configuration
$config = new AirBubbleConfig();
$config->setIndentOutput(false);
$config->setTemplateBasePath(realpath(__DIR__ . "/app/templates/"));

// Use the configuration for all AirBubble instances
AirBubble::setConfiguration($config);
```

## Data binding

With AirBubble, you are able to bind data in templates from PHP. To do this, you have to use `\ElementaryFramework\AirBubble\AirBubble::set(string, object)`.

- The first parameter is a `string`, which represent the variable name of the data in the template.
- The second parameter is an `object`, which represent the value of the data.

The second parameter can be of all primitive types in PHP (`string`, `number`, `array`, `boolean`, `null`, etc...) or (in the case of an user-defined type) a class which implements `\ElementaryFramework\AirBubble\Data\IAirBubbleDataContext`.

To use the data sent from PHP in the template, you have to write `${variable_name}` where you want to use your value (`variable_name` represents the name you pass as the first parameter of `\ElementaryFramework\AirBubble\AirBubble::set()`)

### Example of primitive type data binding

**test.bubble**: Template

```xml
<!DOCTYPE html>
<b:bubble xmlns:b="http://bubble.na2axl.tk/schema">
  <html lang="en">

    <head>
      <meta charset="UTF-8"/>
      <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
      <meta http-equiv="X-UA-Compatible" content="ie=edge"/>
      <title>AirBubble Template Test</title>
    </head>

    <body>
      <b:text value="${hello}"/>
      <br/>
      With AirBubble, you can pass to the template all supported primitive types of PHP!
      <ul>
        <li>String: ${string}</li>
        <li>Number: ${number}</li>
        <li>Boolean: ${bool}</li>
        <li>Array: ${array[0]}, ${array[1]} !</li>
        <li>Associative array: ${associative.foo}, ${associative.bar} !</li>
        <li>Null: ${null}</li>
      </ul>
    </body>

  </html>
</b:bubble>
```

**test.php**: Compiler

```php
<?php

use \ElementaryFramework\AirBubble\AirBubble;

// Create a new instance of the compiler
$bubble = new AirBubble();

// Send data to template
$bubble->set("hello", "Hello, World !");
$bubble->set("string", "This is a string sent to the template");
$bubble->set("number", "2627");
$bubble->set("bool", true);
$bubble->set("array", array("Hello", "World"));
$bubble->set("associative", array("foo" => "Hello", "bar" => "World"));
$bubble->set("null", null);

// Compiles the template file and write the output in another
$bubble->compileFile("test.bubble", "test.html");

// Compiles the template file and return the output as string
echo $bubble->renderFile("test.bubble");
```

**test.html**: Compiled output

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta http-equiv="X-UA-Compatible" content="ie=edge" />
    <title>AirBubble Template Test</title>
  </head>

  <body>
    Hello, World ! <br />
    With AirBubble, you can pass to the template all supported primitive types
    of PHP!
    <ul>
      <li>String: This is a string sent to the template</li>
      <li>Number: 2627</li>
      <li>Boolean: true</li>
      <li>Array: Hello, World !</li>
      <li>Associative array: Hello, World !</li>
      <li>Null:</li>
    </ul>
  </body>
</html>
```

> **NOTE**: The value of `null` is not displayed.

### Example of data binding with data context

**test.bubble**: Template

```xml
<!DOCTYPE html>
<b:bubble xmlns:b="http://bubble.na2axl.tk/schema">
  <html lang="en">

    <head>
      <meta charset="UTF-8"/>
      <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
      <meta http-equiv="X-UA-Compatible" content="ie=edge"/>
      <title>AirBubble Template Test</title>
    </head>

    <body>
      <b:text value="${hello}"/>
      <br/>
      With AirBubble, you can pass to the template a data context, which allows you to use all public members (methods and properties) of a class in your template!
      <ul>
        <li>Is ${username} ?: ${context.isUser(${username})}</li>
        <li>Username: ${context.data.username}</li>
        <li>Email: ${context.data.email}</li>
        <li>Activated: ${context.isActivated()}</li>
        <li>Banished: ${context.isBanished()}</li>
      </ul>
    </body>

  </html>
</b:bubble>
```

**user.php**: Data context

```php
<?php

use \ElementaryFramework\AirBubble\Data\IAirBubbleDataContext;

class User implements IAirBubbleDataContext {

    public $data = array(
        "id" => 1,
        "username" => "na2axl",
        "password" => "1234567890",
        "email" => "ax.lnana@outlook.com",
        "banished" => false,
        "activated" => true,
        "administrator" => true
    );

    public function isAdmin() {
        return $this->data["administrator"];
    }

    public function isBanished() {
        return $this->data["banished"];
    }

    public function isActivated() {
        return $this->data["activated"];
    }

    public function isUser($username) {
        return $this->data["username"] === $username;
    }
}
```

**test.php**: Compiler

```php
<?php

// Require the data context
require_once "user.php";

use \ElementaryFramework\AirBubble\AirBubble;

// Create a new instance of the compiler
$bubble = new AirBubble();

// Send data to template
$bubble->set("hello", "Hello, World !");
$bubble->set("username", "whitney");
$bubble->set("context", new User());

// Compiles the template file and write the output in another
$bubble->compileFile("test.bubble", "test.html");

// Compiles the template file and return the output as string
echo $bubble->renderFile("test.bubble");
```

**test.html**: Compiled output

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta http-equiv="X-UA-Compatible" content="ie=edge" />
    <title>AirBubble Template Test</title>
  </head>
  <body>
    Hello, World ! <br />
    With AirBubble, you can pass to the template a data context, which allows
    you to use all public members (methods and properties) of a class in your
    template!
    <ul>
      <li>Is whitney ?: false</li>
      <li>Username: na2axl</li>
      <li>Email: ax.lnana@outlook.com</li>
      <li>Activated: true</li>
      <li>Banished: false</li>
    </ul>
  </body>
</html>
```

## Functions

In AirBubble templates you are able to call native PHP functions and built-in functions. Every calls must be wrapped in **double** braces (**`{{`** and **`}}`**). All of built-in AirBubble functions must start with an **`@`** to create a difference with native PHP functions.

### Example

**test.bubble**: Template

```xml
<!DOCTYPE html>
<b:bubble xmlns:b="http://bubble.na2axl.tk/schema">
  <html lang="en">

    <head>
      <meta charset="UTF-8"/>
      <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
      <meta http-equiv="X-UA-Compatible" content="ie=edge"/>
      <title>AirBubble Template Test</title>
    </head>

    <body>
      <b:text value="{{ strtoupper(${hello}) }}"/>
      <br/>
      With AirBubble, you can call native PHP functions or built-in functions in your template. All you need is to use <b>double braces</b> to wrap your call in!
      <br/>
      <b:text element="p" value="{{ @truncate(${long_text}, 30) }}" />
      The previous (very) long text have {{ strlen(${long_text}) }} characters and have been certainly truncated in 30 characters.
    </body>

  </html>
</b:bubble>
```

**test.php**: Compiler

```php
<?php

use \ElementaryFramework\AirBubble\AirBubble;

// Create a new instance of the compiler
$bubble = new AirBubble();

// Send data to template
$bubble->set("hello", "Hello, World !");
$bubble->set("long_text", "Qui aliquip excepteur qui aliquip aliqua. Quis eiusmod ad duis pariatur veniam mollit pariatur sunt velit ea dolor non ex cupidatat. Laboris occaecat cupidatat esse aliqua sit mollit mollit consectetur officia eiusmod minim ut minim. Tempor excepteur esse ad officia fugiat qui veniam. Ex sunt ut elit consequat. Ea do aute ea sunt. Est pariatur fugiat ullamco eiusmod cupidatat duis duis excepteur voluptate qui. Consequat ullamco consectetur id labore.");

// Compiles the template file and write the output in another
$bubble->compileFile("test.bubble", "test.html");

// Compiles the template file and return the output as string
echo $bubble->renderFile("test.bubble");
```

**test.html**: Compiled output

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta http-equiv="X-UA-Compatible" content="ie=edge" />
    <title>AirBubble Template Test</title>
  </head>
  <body>
    HELLO, WORLD ! <br />
    With AirBubble, you can call native PHP functions or built-in functions in
    your template. All you need is to use <b>double braces</b> to wrap your call
    in! <br />
    <p>Qui aliquip excepteur qui a...</p>
    The previous (very) long text have 454 characters and have been certainly
    truncated in 30 characters.
  </body>
</html>
```

### Bubble functions list

- **`@upper(string text)`**: Transform your `text` in uppercase.
- **`@lower(string text)`**: Transform your `text` in lowercase.
- **`@capitalize(string text)`**: Capitalize the first letter of your `text`.
- **`@spacify(string text, string space = " ")`**: Insert space (or optionally a given string) between all characters of the `text`.
- **`@strip(string text, string space = " ")`**: Replaces multiple spaces, new lines and tabulations by a space (or optionally a given string).
- **`@truncate(string text, int length = 80, string trunk = "...", bool trunkWord = false, bool trunkMiddle = false)`**: Truncates a string to the given length.
  - `text`: The string to truncate.
  - `length`: The truncated string length.
  - `trunk`: The string to insert at the truncated position.
  - `trunkWord`: Define if we break words (false) or not (true).
  - `trunkMiddle`: Define if we truncate at the middle of the string (true) or not (false).

## Functions context

All template functions are found in a `FunctionsContext`. The default context of AirBubble is `\ElementaryFramework\AirBubble\Data\FunctionsContext`, and contains all default bubble's functions. You are able to create your own context to call custom functions in your templates, you just have to create a new class which extends the default AirBubble's functions context.

**CustomFunctionsContext.php**: Custom functions context

```php
<?php

use \ElementaryFramework\AirBubble\Data\FunctionsContext;

class CustomFunctionsContext extends FunctionsContext
{
    public function replaceSpacesWithDashes($string)
    {
        return str_replace(" ", "-", $this->lower($string));
    }
}
```

**test.bubble**: Template

```xml
<!DOCTYPE html>
<b:bubble xmlns:b="http://bubble.na2axl.tk/schema">
  <html lang="en">

    <head>
      <meta charset="UTF-8"/>
      <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
      <meta http-equiv="X-UA-Compatible" content="ie=edge"/>
      <title>AirBubble Template Test</title>
    </head>

    <body>
      <b:text value="{{ strtoupper(${hello}) }}"/>
      <br/>
      With AirBubble, you can call native PHP functions, built-in functions, or your custom set of functions in your template. All you need is to use <b>double braces</b> to wrap your call in!
      <br/>
      <b:text element="p" value="{{ @replaceSpacesWithDashes(@truncate(${long_text}, 30)) }}" />
      The previous (very) long text have {{ strlen(${long_text}) }} characters and have been certainly truncated in 30 characters, transformed in lowercase, and all spaces become dashes.
    </body>

  </html>
</b:bubble>
```

**test.php**: Compiler

```php
<?php

require_once "CustomFunctionsContext.php";

use \ElementaryFramework\AirBubble\AirBubble;
use \ElementaryFramework\AirBubble\Util\EvalSandBox;

// We define the custom functions context
EvalSandBox::setFunctionsContext(CustomFunctionsContext::class);

// Create a new instance of the compiler
$bubble = new AirBubble();

// Send data to template
$bubble->set("hello", "Hello, World !");
$bubble->set("long_text", "Qui aliquip excepteur qui aliquip aliqua. Quis eiusmod ad duis pariatur veniam mollit pariatur sunt velit ea dolor non ex cupidatat. Laboris occaecat cupidatat esse aliqua sit mollit mollit consectetur officia eiusmod minim ut minim. Tempor excepteur esse ad officia fugiat qui veniam. Ex sunt ut elit consequat. Ea do aute ea sunt. Est pariatur fugiat ullamco eiusmod cupidatat duis duis excepteur voluptate qui. Consequat ullamco consectetur id labore.");

// Compiles the template file and write the output in another
$bubble->compileFile("test.bubble", "test.html");

// Compiles the template file and return the output as string
echo $bubble->renderFile("test.bubble");
```

**test.html**: Compiled output

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta http-equiv="X-UA-Compatible" content="ie=edge" />
    <title>AirBubble Template Test</title>
  </head>
  <body>
    HELLO, WORLD ! <br />
    With AirBubble, you can call native PHP functions, built-in functions, or
    your custom set of functions in your template. All you need is to use
    <b>double braces</b> to wrap your call in! <br />
    <p>qui-aliquip-excepteur-qui-a...</p>
    The previous (very) long text have 454 characters and have been certainly
    truncated in 30 characters, transformed in lowercase, and all spaces become
    dashes.
  </body>
</html>
```

## Conditions

Some times you need to render a specific part of your template and hide another, depending on a certain condition.
In AirBubble, you are able to do this by using the **`b:condition`** tag.

```xml
<b:condition>
  <if condition="...">
    <b:text value="Text rendered if this condition is satified." />
  </if>
  <elseif condition="...">
    <b:text value="Text rendered if this condition is satified." />
  </elseif>
  <else>
    <b:text value="Text rendered when no condition is satisfied." />
  </else>
</b:condition>
```

The value of the `condition` attribute must be a **boolean**, which can be strongly typed (eg: `condition="{{ true }}"`),
a template variable (eg: `condition="${userIsConnected}"`), a data context method or property (eg: `condition="${sessionManager.isActiveSession()}"`),
or a function call (eg: `condition="{{ file_exists(${user.avatarPath}) }}"`).

## Loops

In AirBubble template you can create two kind of loops, `for` loops and `foreach` loops.

### `for` loop

A `for` loop allow you to repeat a block rendering for a given number of time. The syntax of the `for` loop is:

```xml
<b:for var="variable_name" from="start_number" to="end_number">
  <!-- Your content -->
</b:for>
```

#### Examples

Example 1: **Basic example**

```xml
<b:for var="i" from="1" to="5">
  <b:text element="p" value="Iteration ${i}: Hello, World !" />
</b:for>
```

Example 2: **Create a `ul` list from array:**

```php
$bubble->set("list", array("Item 1", "Item 2", "Item 3", "Item 4"));
$bubble->set("nb_items" , count($bubble->get("list")));
```

```xml
<ul>
  <b:for var="i" from="0" to="{{ ${nb_items} - 1 }}">
    <b:text element="li" value="${list[${i}]}" />
  </b:for>
</ul>
```

OR

```xml
<ul>
  <b:for var="i" from="0" to="{{ ${nb_items} - 1 }}">
    <b:text element="li" value="${list.${i}}" />
  </b:for>
</ul>
```

> **NOTE**: `from` and `to` attributes values are inclusive.

### `foreach` loop

A `foreach` loop allows you to pass through each values of an **iterable** object. The syntax
of the `foreach` loop is:

```xml
<b:foreach value="iterable value" key="variable_name" var="variable_name">
  <!-- Your content -->
</b:foreach>
```

#### Examples

Example 1: **Building a list**

```php
$bubble->set("listItems", array("Item 1", "Item 2", "Item 3", "Item 4"));
```

```xml
<ol>
  <b:foreach value="${listItems}" var="item">
    <li>${item}</li>
  </b:foreach>
</ol>
```

> **NOTE**: The `key` attribute is optional. Only `value` and `var` attributes are mandatory.

Example 2: **Select dropbox**

```php
$bubble->set("userOptions", array("opt1" => "Option 1", "opt12" => "Option 2", "opt3" => "Option 3", "opt4" => "Option 4"));
```

```xml
<select>
  <b:foreach value="${userOptions}" key="option_id" var="option_name">
    <option value="${option_id}">${option_name}</option>
  </b:foreach>
</select>
```

## Data tables