Here are the group's coding standards for Javascript. They are based on the jQuery standards, found here: https://contribute.jquery.org/style-guide/js/.

For new users of the langauge, there is a recommended tutorial found here: https://www.w3schools.com/js/default.asp.

Users are recommended to install JSHint (http://jshint.com/install/) and the .jshintrc configuration file from the repository to check their code before committing.

# Coding Standards

## Spacing

Liberal spacing is encouraged, to improve human readability. This helps the person writing the code, and also any other people who will maintain the code in future.

* Indentation with tabs.
* No whitespace at the end of line or on blank lines.
* Lines should be no longer than 80 characters, and must not exceed 100 (counting tabs as 4 spaces). The only exceptions are for long regexes, and URLs in comments.
* if/else/for/while/try always have braces and always go on multiple lines.
* Unary special-character operators (e.g., !, ++) must not have space next to their operand.
* Any , and ; must not have preceding space.
* Any ; used as a statement terminator must be at the end of the line.
* Any : after a property name in an object definition must not have preceding space.
* The ? and : in a ternary conditional must have space on both sides.
* No filler spaces in empty constructs (e.g., {}, [], fn())
* New line at the end of each file.
* If the entire file is wrapped in a closure, the function body is not indented.

### Bad Examples

    if(condition) doSomething();
    while(!condition) iterating++;
    for(var i=0;i<100;i++) object[array[i]] = someFn(i);

### Good Examples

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

## Object and Array Expressions

Object and array expressions can be on one line if they are short (remember the line length limits). When an expression is too long to fit on one line, there must be one property or element per line, with the opening and closing braces each on their own lines. Property names only need to be quoted if they are reserved words or contain special characters:

### Bad Examples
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
 
### Good Examples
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

## Multi-line Statements

When a statement is too long to fit on one line, line breaks must occur after an operator.

### Bad Example
    var html = "<p>The sum of " + a + " and " + b + " plus " + c
        + " is " + (a + b + c);
 
### Good Examples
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

### Chained Method Calls

When a chain of method calls is too long to fit on one line, there must be one call per line, with the first call on a separate line from the object the methods are called on. If the method changes the context, an extra level of indentation must be used.

    elements
        .addClass("foo")
        .children()
            .html("hello")
        .end()
        .appendTo("body");
  
Defining a new function as part of a chained method call is acceptable, as long as the function is fairly simple. If the function is more than a few lines, or requires even simple logic, it should be defined beforehand.

    var button = $("<button/>")
        .addClass("btn-default")
        .attr("id","add-button")
        .attr("type","button")
        .click(function() {
            addDownloadURL();
            increment++;
        });

### Constructors

Constructor functions should always be invoked with argument lists, even when such lists are empty.

    throw new Error();
    when = time || new Date();

### Equality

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

## Type Checks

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

## Comments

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

## Quotes

Double quotes should be always be used.

    var double = "I am wrapped in double quotes";

Strings that require inner quoting must use double outside and single inside.

    var html = "<div id='my-id'></div>";

## Semicolons

Each statement should end in a semicolon. Reliance on ASI (automatic semicolon insertion) is not encouraged.

## Naming Conventions

Variable and function names should be full words, using camel case with a lowercase first letter. Names should be descriptive but not excessively so. Exceptions are allowed for iterators, such as the use of i to represent the index in a loop. Constructors do not need a capital first letter.

    var labelContainer = $("<tr/>").attr("id","date-label-container");
    var dateInputContainer = $("<tr/>").attr("id","date-input-container");

## Switch Statements

When using switch statements:

* Use a break for each case other than default.
* Align case statements with the switch.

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