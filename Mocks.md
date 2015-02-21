Unit testing frameworks are often complemented by libraries that support stubbing and mocking. In object-oriented languages, we are interested in mocking method calls on objects that collaborate with the code under test. For non-object-oriented mainframe Cobol, we are interested in mocking the behavior of interactions with external resources such as files, subprograms, and runtime facilities. The concept is similar, but the details are different.

Generally a mock can do a couple of things - it can return a specified value when called, and it can track the number of times the code under test accessed it. The current version of this framework supports basic mocking functionality for batch file accesses. For example:

```
    MOCK FILE MY-FILE
        ON OPEN STATUS IS FILE-NOT-FOUND
    END-MOCK
    . . .
    EXPECT MY-FILE-STATUS TO BE '35'
    VERIFY FILE MY-FILE READ HAPPENED ONCE
```

The framework also supports mocking the behavior of CICS commands. For example:

```
    MOCK CICS READ 
        DATASET('FILENAME') 
        RIDFLD(WS-KEY) 
        INTO(WS-RECORD) 
        LENGTH(256)
        MOVE 'AAAAABBBBBCCCCCDDDDDEEEEE' TO WS-RECORD
    END-MOCK
    . . .
    EXPECT WS-FIELD-3 TO BE 'CCCCC'
    VERIFY CICS READ 
        DATASET('FILENAME') HAPPENED ONCE
        RIDFLD(WS-KEY) 
        INTO(WS-RECORD) 
        LENGTH(256)
    HAPPENED ONCE
```




The intent of this project is to support mocks for the following types of external references:

* EXEC CICS (CICS) - basic support in place
* Files (batch) - current support is very basic
* Paragraphs - not supported yet
* DB/2 (batch) - not supported yet
* CALL (batch, CICS) - not supported yet
* EXEC SQL (CICS) - not supported yet

The current version has rudimentary support for mocking batch file operations. Limitations:

* It will identify an I/O statement only if the I/O verb is the first token on the line.
* It doesn't handle I/O statements that span more than one line in the source file.
* It doesn't handle READ INTO.
* It doesn't handle WRITE FROM. 

It can mock this:

```
    READ INPUT-FILE
```

...but not this:

```
    READ INPUT-FILE
        INTO WS-DETAIL-RECORD
        AT END
            SET END-OF-INPUT TO TRUE
        NOT AT END
            PERFORM 2000-PROCESS-DETAIL-RECORD
    END-READ    
```

Watch this space for updates.
