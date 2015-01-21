Unit testing frameworks are often complemented by libraries that support stubbing and mocking. In object-oriented languages, we are interested in mocking method calls on objects that collaborate with the code under test. For non-object-oriented mainframe Cobol, we are interested in mocking the behavior of interactions with external resources such as files, subprograms, and runtime facilities. The concept is similar, but the details are different.

The intent of this project is to support mocks for the following types of external references:

* Files (batch) - current support is very basic
* DB/2 (batch) - not supported yet
* CALL (batch, CICS) - not supported yet
* EXEC CICS (CICS) - not supported yet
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

* It should automatically mock OPEN and CLOSE statements for any file that has other mocks specified; it currently handles only the statement that it has just found.

We want you to be able to do this:

```
    MOCK INPUT-FILE
        ON READ RECORD IS 'FAKERECORD1234567890'
    END-MOCK
```

...but for now you have to do this:

```
    MOCK INPUT-FILE
        ON OPEN STATUS IS OK
    END-MOCK
    MOCK INPUT-FILE
        ON CLOSE STATUS IS OK
    END-MOCK
    MOCK INPUT-FILE
        ON READ RECORD IS 'FAKERECORD1234567890'
    END-MOCK
```

Watch this space for updates.
