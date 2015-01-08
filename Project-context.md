People might argue that we can use Cobol differently than we do in this project. Here is some context to explain why we aren't doing so.

### We're not talking about Object Cobol

There is such a thing as [object-oriented Cobol](http://www.cobolstandard.info/wg4/wg4.html). In fact, several implementations are available. However, our goal with this project is to support automated unit testing and test-driven development for existing, "legacy" Cobol applications running on IBM mainframes. In that environment, object-oriented Cobol is not widely used. In this document, the term "object-oriented language" excludes object-oriented Cobol by definition.

### We're not talking about *nix and Windows development

GNU Cobol is well-suited to *nix and Windows software development. This project is based on GNU Cobol, but its goal is not to target *nix and Windows systems. We aim to provide tools for mainframe programmers to enable offline automated unit testing and test-driven development of applications that will be hosted on a mainframe system. Compatibility with legacy mainframe Cobol syntax and style is key. Therefore, features of GNU Cobol that are compelling in their own right, but that are not compatible with mainframe Cobol, are not of interest for this project. 

## Culture and automated unit testing in Cobol

The first challenge to meet when adopting practices like unit testing and test-driven development (TDD) for Cobol is not technical, but cultural. Historically, the Cobol community has not adopted these practices. As the competitive business environment continues to call for ever-shorter time to market, we are finding it necessary to bring existing Cobol applications into the world of frequent check-in cycles, continuous integration, and continuous delivery. The old school mindset that accepts long lead times is no longer adequate. Assuming we can cross the cultural barrier, what technical challenges do we face to enable rapid development cycles for Cobol applications?

The first step toward unit testing is for Cobol programmers to think about testing smaller chunks of code than they have historically done. Come to think of it, many Cobol programmers do not understand that testing is part of their job at all; so thinking about smaller chunks may be the _second_ step. In any case, it's a pretty early step. 

## Technical differences

Let's examine some of the differences between legacy Cobol and object-oriented languages that make it challenging to come up with a practical unit testing framework. 

### Cobol doesn't really have variables

A Cobol program looks at memory differently than object-oriented languages in that (on the mainframe) it does not use a stack and heap. Data Division definitions are unlike variable declarations in C or Java; they are more like peep-holes into a contiguous series of virtual memory addresses. A definition like this:

```
        WORKING-STORAGE SECTION.
        . . .
           10  PHONE-NUMBER         PIC X(10) VALUE LOW-VALUES.
        . . .   
```

is a shorthand way of saying, &quot;10 bytes of memory starting at the offset from the beginning of Working Storage that is represented by the token ```PHONE-NUMBER```.&quot; The PIC (short for PICTURE) clause specifying &quot;X&quot; tells the compiler to expect character data in this segment of memory, so that when our code refers to the token PHONE-NUMBER, the compiler will generate appropriate machine instructions for manipulating character data. This is not strictly enforced, however, and it is possible to overwrite fields with data of the wrong type. The VALUE clause tells the compiler to generate code that initializes this segment of memory to binary zeroes (&quot;LOW-VALUES&quot;) when the program starts. 

We loosely refer to ```PHONE-NUMBER``` as a &quot;variable,&quot; but it's really just a label for a series of contiguous virtual memory locations at a certain offset from a known starting address, plus a few hints to the compiler. &quot;Variables&quot; in Cobol are really _fields_, or regions of memory. (Note: We also loosely refer to variables as &quot;fields&quot; in languages where they are _not_ peep-holes into a contiguous series of virtual memory addresses. Go figure.)

Object-oriented languages work differently. For instance, in Java, this sort of declaration has a very different meaning:

```
           protected String phoneNumber = null;
```

This declares a name that represents a _reference_ (an object that contains a pointer to another object) to an object of class ```java.lang.String```. The location of the object in memory and how the Java runtime manages it are not visible to the programmer. In fact, due to string interning, many variables in many objects may refer to the same String object in memory. Conversely, the same reference may point to different String objects at different points during a program's execution. This is because String objects are immutable; when your program sets a String variable to a new value, the runtime instantiates a new String object at a different memory location than the first one. The sample declaration assigns an initial value of ```null``` to the reference, which means it does not point to an object (its pointer contains binary zeroes).

In Cobol, there is no reference object and no pointer. ```PHONE-NUMBER``` is just a chunk of virtual storage. Its virtual storage address remains the same as long as the program is loaded in memory.

### In Cobol, all references to data are global

In the example above, the Java ```protected``` keyword specifies that the variable ```phoneNumber``` is visible to code that resides in the same class as the one in which it is declared, in any of its subclasses, and in any classes in the same _package_ (a way of grouping related Java classes together for deployment). The variable cannot be referenced by other code in the application. Doing so causes a compile-time error.

All changes to data in the Data Division of a Cobol program affect the entire program. There is no equivalent to the concepts of _scope_ or _visibility_ in Cobol. You can't declare a local variable inside a paragraph. Everything in the program is visible to all parts of the program. Except for Object Cobol (and very little legacy code was written in Object Cobol), you cannot subclass a Cobol program to override a single paragraph, as we sometimes do for test purposes in object-oriented languages.

### Cobol doesn't have objects or classes

The [String class in Java](http://docs.oracle.com/javase/7/docs/api/java/lang/String.html) encapsulates functionality relevant to manipulating string-type data. It's the same with other object-oriented languages, like [C#](http://msdn.microsoft.com/en-us/library/system.string%28v=vs.110%29.aspx), [Objective C](https://developer.apple.com/library/mac/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/), [C++](http://www.cplusplus.com/reference/string/string/), [Smalltalk](https://www.gnu.org/software/smalltalk/manual-base/html_node/String.html), [Ruby](http://www.ruby-doc.org/core-2.1.5/String.html), [Python](https://docs.python.org/2/library/string.html), [Eiffel](http://smarteiffel.loria.fr/libraries/api/lib.d/string.d/loadpath.se.d/STRING/ANY.html), [Erlang](http://www.erlang.org/doc/man/string.html), and...well, [_all_ of them](http://en.wikipedia.org/wiki/Comparison_of_programming_languages_%28string_functions%29).

For instance, to find out if the string "John Smith" contains the substring "Sm", you can write the following Java code

```java
    String name = "John Smith";
    boolean result = name.contains("Sm");
```

or the following Ruby code

```ruby
    name = "John Smith"
    result = name.include? "Sm"
```

or the following Smalltalk code

```smalltalk
    name := "John Smith"
    result := name includesString: "Sm"
```

and so on using any object-oriented language. To do the same thing with Cobol, you have to use a non-object-oriented approach such as the INSPECT verb:

```
      . . .
WORKING-STORAGE SECTION.
   01  TEST-STRING                      PIC X(30)
       VALUE 'green eggs and ham'.
   01  SEARCH-STRING                    PIC X(05)
       VALUE 'green'.
   01  MATCH-COUNT                      PIC 9.
       . . .
   PROCEDURE DIVISION.
       . . .

       MOVE ZERO TO MATCH-COUNT 
       INSPECT TEST-STRING TALLYING MATCH-COUNT
           FOR ALL SEARCH-STRING.
       . . .
```

The difference is that the INSPECT verb does not "belong" to TEST-STRING, while the Java ```String``` class defines a ```contains``` method that is specific to String objects.

The Cobol Data Division entry with the label ```PHONE-NUMBER``` doesn't know what character-type data is and doesn't know what a "phone number" is. There's no such thing as ```PHONE-NUMBER.INCLUDES```. It's just an offset and length of a chunk of memory that has been allocated to the program. You can declare it as PIC X but nothing prevents your moving numerical or binary data into it. You can move too much data into it and overwrite whatever happens to follow it in memory. There's almost no built-in protection against populating a field with invalid data, and very little built-in support for manipulating data values.

### A Cobol paragraph is not a function or method

As a general rule in software development, a &quot;unit test&quot; exercises a single path through a single _unit_ of code, where &quot;unit&quot; refers to the smallest meaningful chunk of code the particular programming language defines. In C, the smallest meaningful chunk of code is a _function_. In Java, the smallest meaningful chunk of code is a _method_. So, a unit test for a C program would exercise a single path through a single function, and a unit test for a Java class would exercise a single path through a single method. If the method can have valid vs. invalid arguments, or if it contains conditional logic, or an exception is possible, then more than one unit test will be needed to exercise all execution paths.

In Cobol, the conceptual equivalent of a function or method is the _paragraph_. Therefore, we want to be able to test individual paragraphs in a Cobol program. But Cobol works quite differently from C or Java. A paragraph may be _conceptually_ similar to a method, but it is not _implemented_ like a method. 

A paragraph is a procedural block. It does not take arguments and does not return a value. It may modify data defined in the Data Division, but does not handle input and output values in the same way as a function or method.

## Organizing Cobol code to enable automated unit testing

If we want to run automated unit tests against a Cobol program, we need a way to isolate the individual paragraphs containing logic that is worthwhile to test at the &quot;unit&quot; level. Of course, we will also test the overall functionality of the program as a whole, in its normal runtime context. One level of automated testing does not obviate the need for other levels of automated testing. 

Look for the sample program, ```CONVERT.CBL```. The purpose of the program is to convert an input file into a different format and write the converted data to an output file. It is a simplified example of a very common type of batch program in mainframe environments. 

Three versions of the program are provided. ```CONVERT-BAD.CBL``` is organized in the same way as many legacy Cobol programs: All the logic of the program is located in the same paragraph. This sort of design is sometimes called _spaghetti code_. To test this paragraph as a &quot;unit&quot; would be no different than testing the whole program, as there is no way to execute any subset of the logic in isolation. We can only test the whole program, which would be a &quot;functional&quot; or &quot;integration&quot; test, and not a &quot;unit&quot; test.

The second version is called ```CONVERT-BAD2.CBL```. This version is the same as ```CONVERT-BAD.CBL``` except that the logically-distinct segments of functionality are visually separated by comments. This version also can't be unit tested, paragraph by paragraph, but the comments help us to see where we could tease the code apart into separate paragraphs. Many legacy programs contain comments like this to help programmers understand the functionality of the code. 

The logical points in source code where we can separate chunks of code without breaking the functionality are called _seams_. The analogy is with the seams in your clothing, which are the easiest places to pull the clothing apart. (Note: It's only an analogy. In most cases, it is more desirable to pull your monolithic code apart than it is to pull your clothing apart.)

The third version is called ```CONVERT.CBL```. This version illustrates the way to organize source code so that the individual paragraphs can be unit tested in isolation, without having to set up a full run of the program with real datasets. Input/output processing and initialization logic are separated from &quot;business logic.&quot; Small, discrete pieces of functionality are coded in separate paragraphs. Those paragraphs have no runtime dependencies on anything external to the program. This allows a unit test case to perform a single paragraph without requiring all the program's runtime dependencies to be in place.

Some people who are new to the idea of unit testing worry that a multitude of tiny paragraphs will cause performance problems compared with inline code. There is no need for worry, as the Cobol optimizer is very mature and will inline the paragraphs appropriately. For purposes of human readability and code testability, it's more important to keep the distinct chunks of logic nicely separated than it is to try and hand-optimize the source code for runtime performance. (Note: Yes, you are a highly skilled programmer. No, you will not be able to hand-optimize your code more effectively than the optimizer. Don't waste your time trying.)

Before you can start writing unit tests against legacy Cobol programs, it's possible you will have to reorganize the code in a way similar to changing ```CONVERT-BAD.CBL``` into ```CONVERT.CBL```. This sort of modification, which changes the internal structure of code without changing its behavior, is called _refactoring_. The analogy is with algebra, in which we can refactor expressions in ways that change their form without changing their meaning.
