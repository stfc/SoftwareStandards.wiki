# Recommended Pages

## Tutorial

For new users of the langauge, there is a recommended tutorial found here: https://www.w3schools.com/js/default.asp.

## Tools and Libraries

JSHint is a linting tool. It runs over javascript code, and identifies how well the code adheres to a set of coding standards. Users are recommended to install it (http://jshint.com/install/) and the .jshintrc configuration file from the repository to check their code before committing.

# Coding Standards

Here are the group's coding standards for Javascript. They are based on the jQuery standards, found here: https://contribute.jquery.org/style-guide/js/.

## 1. Layout

### 1.1 Line lengths

Generally, each line of code should be at most 80 characters long. This limit may be broken if needed (for example, for long strings such as URLs), but this should only be done if the code remains readable.

### 1.2 Indentation

Indentation should be used to produce readable and maintainable code. It should be to indicate the body of a function or control statement, such as a for or while loop.

The method of indentation must be consistent across a project: either using tabs, or a set number of spaces. The preferred method for Javascript is to use tabs.

### 1.3 Spacing

Liberal spacing is encouraged, to improve human readability. This helps the person writing the code, and also any other people who will maintain the code in future.

* No whitespace at the end of line or on blank lines.
* if/else/for/while/try always have braces and always go on multiple lines.
* Unary special-character operators (e.g., !, ++) must not have space next to their operand.
* Any , and ; must not have preceding space.
* Any ; used as a statement terminator must be at the end of the line.
* Any : after a property name in an object definition must not have preceding space.
* The ? and : in a ternary conditional must have space on both sides.
* No filler spaces in empty constructs (e.g., {}, [], fn())
* New line at the end of each file.

#### Bad Examples

    if(condition) doSomething();
    while(!condition) iterating++;
    for(var i=0;i<100;i++) object[array[i]] = someFn(i);

#### Good Examples

    var i = 0;
    
    if (condition) {
        doSomething();
    } else if (otherCondition) {
        somethingElse();
    } else {
        otherThing();
    }
     
    while (!condition) {
        iterating++;
    }

### 1.4 Multi-line Statements

When a statement is too long to fit on one line, line breaks must occur after an operator.

#### Bad Example
    var html = "<p>The sum of " + a + " and " + b + " plus " + c
        + " is " + (a + b + c);
 
#### Good Examples
    var html = "<p>The sum of " + a + " and " + b + " plus " + c +
        " is " + (a + b + c);

Lines should be broken into logical groups if it improves readability, such as splitting each expression of a ternary operator onto its own line even if both will fit on a single line.

    var baz = firstCondition(foo) && secondCondition(bar) ?
              qux(foo, bar) :
              foo;   

When a conditional is too long to fit on one line, successive lines must be indented one extra level to distinguish them from the body.

    if ( firstCondition() && secondCondition() &&
            thirdCondition() ) {
        doStuff();
    }

### 1.5 Chained Method Calls

When a chain of method calls is too long to fit on one line, there must be one call per line, with the first call on a separate line from the object the methods are called on. If the method changes the context, an extra level of indentation must be used.

    elements
        .addClass("foo")
        .children()
            .html("hello")
        .end()
        .appendTo("body");
  
### 1.6 Object and Array Expressions

Object and array expressions can be on one line if they are short (remember the line length limits). When an expression is too long to fit on one line, there must be one property or element per line, with the opening and closing braces each on their own lines. Property names only need to be quoted if they are reserved words or contain special characters:

#### Bad Examples
    map = { ready: 9,
        when: 4, "you are": 15 };
     
    array = [ 9,
        4,
        15 ];
 
    array = [ {
        key: val
    } ];
 
    array = [ {
        key: val
    }, {
        key2: val2
    } ];
 
#### Good Examples
    map = { ready: 9, when: 4, "you are": 15 };
    //Alternatively
    map = {
        ready: 9,
        when: 4,
        "you are": 15
    };

    array = [ 9, 4, 15 ];
    //Alternatively
    array = [
        9,
        4,
        15
    ];
     
    array = [ { key: val } ];
     
    array = [ { key: val }, { key2: val2 } ];
     
    array = [
        { key: val },
        { key2: val2 }
    ];

## 2. Variable and Function Declarations

### 2.1 Naming conventions

Variable and function names should be full words. This may be relaxed (for example, using i as an index in a for loop), but the purpose of the variable or function should be immediately clear from the name.

Ideally, names should be in camel case, with a lower case first letter. This should be used on all new projects. However, if a project is already using another convention (such as lower case names with underscores as spaces), then this convention should be followed.

    var labelContainer = $("<tr/>").attr("id","date-label-container");
    var dateInputContainer = $("<tr/>").attr("id","date-input-container");

### 2.2 Function Length

Excessively long functions are discouraged, to improve readability. As a general rule, if a function is significantly longer than a single screen, consider splitting it into several shorter functions. There may be times when this is impossible or impractical, but this should be avoided if possible. 

### 2.3 Functions as Chained Methods

Defining a new function as part of a chained method call is acceptable, as long as the function is fairly simple. If the function is more than a few lines, or requires even simple logic, it should be defined beforehand.

    //Example of a two-line function defined as a chained method.
    var button = $("<button/>")
        .addClass("btn-default")
        .attr("id","add-button")
        .attr("type","button")
        .click(function() {
            addDownloadURL();
            increment++;
        });

## 3. Comments

Comments are encouraged in code, especially in situations where an unusual approach is taken. If a workaround is taken from an online source, the link should be included in a comment, along with why the workaround is needed.

Comments are always preceded by a blank line. Comments start with a capital first letter, but don't require a period at the end, unless you're writing full sentences. There must be a single space between the comment token and the comment text.

Single line comments go over the line they refer to:

    // We need an explicit "bar", because later in the code foo is checked.
    var foo = "bar";
 
    // Even long comments that span
    // multiple lines use the single
    // line comment form.

Multi-line comments are only used for file and function headers.

Inline comments are allowed as an exception when used to annotate special arguments in formal parameter lists or when needed to support a specific development tool:
	

    function foo(types, selector, data, fn, /* INTERNAL */ one) {
        // Do stuff
    }

## 4. Error Handling

Error handling is required for reliability and resilience. Errors should be handled gracefully, and fully logged to the console to aid debugging.

Generally, specific exceptions should be thrown and handled, rather than a general Exception.

## 5. Language Specific Standards

### 5.1 Semicolons

Each statement should end in a semicolon. Reliance on ASI (automatic semicolon insertion) is not encouraged.

### 5.2 Quotes

Double quotes should be always be used.

    var double = "I am wrapped in double quotes";

Strings that require inner quoting must use double outside and single inside.

    var html = "<div id='my-id'></div>";

### 5.3 Constructors

Constructor functions should always be invoked with argument lists, even when such lists are empty.

    throw new Error();
    when = time || new Date();

### 5.4 Equality

Strict equality checks (===) must be used in favor of abstract equality checks (==). The only exception is when checking for undefined and null by way of null. The use of == null is also acceptable in cases where only one of null or undefined may be logically encountered, such as uninitialized variables.

    // Check for both undefined and null values, for some important reason.
    undefOrNull == null;

The following examples of == demonstrate why this is required:

    '' == '0'           // false
    0 == ''             // true
    0 == '0'            // true

    false == 'false'    // false
    false == '0'        // true

    false == undefined  // false
    false == null       // false
    null == undefined   // true

    ' \t\r\n ' == 0     // true

### 5.5 Type Checks

Here are the recommended ways to check types in Javascript.

* String: typeof object === "string"
* Number: typeof object === "number"
* Boolean: typeof object === "boolean"
* Object: typeof object === "object"
* Plain Object: jQuery.isPlainObject( object )
* Function: jQuery.isFunction( object )
* Array: jQuery.isArray( object )
* Element: object.nodeType
* null: object === null
* null or undefined: object == null
* undefined:
    * Global Variables: typeof variable === "undefined"
    * Local Variables: variable === undefined
    * Properties: object.prop === undefined

### 5.6 Switch Statements

When using switch statements:

* Use a break for each case other than default.
* Align case statements with the switch.

`
    switch ( event.keyCode ) {
    case $.ui.keyCode.ENTER:
    case $.ui.keyCode.SPACE:
        x();
        break;
    case $.ui.keyCode.ESCAPE:
        y();
        break;
    default:
        z();
    }
`