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

    // Bad
    if(condition) doSomething();
    while(!condition) iterating++;
    for(var i=0;i<100;i++) object[array[i]] = someFn(i);

### Good Examples

    var i = 0;
    
    if ( condition ) {
        doSomething();
    } else if ( otherCondition ) {
        somethingElse();
    } else {
        otherThing();
    }
     
    while ( !condition ) {
        iterating++;
    }
     
    for ( ; i < 100; i++ ) {
        object[ array[ i ] ] = someFn( i );
    }
     
    try {
     
        // Expressions
    } catch ( e ) {
 
        // Expressions
    }
     
    array = [ "*" ];
     
    array = [ a, b ];
     
    foo( arg );
     
    foo( options, object[ property ] );
     
    foo( [ a, b ], "property", { c: d } );
     
    foo( { a: "alpha", b: "beta" } );
     
    foo( [ a, b ] );
 
    foo( {
        a: "alpha",
        b: "beta"
    } );
     
    foo( function() {
     
        // Do stuff
    }, options );
     
    foo( data, function() {
     
        // Do stuff
    } );