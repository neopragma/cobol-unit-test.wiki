Cobol Unit Test precompiler messages

```
001-E ORIGINAL SOURCE FILE SRCPRG NOT FOUND
```

SRCPRG is the external name of the Cobol program to be tested. The message means the file was not found on OPEN. The OPEN statement returned FILE STATUS 35.

```
002-E ORIGINAL SOURCE FILE SRCPRG CAN'T BE OPENED FOR INPUT
```

SRCPRG is the external name of the Cobol program to be tested. The message means the precompiler does not have 'read' permission on the file. The OPEN statement returned FILE STATUS 37.

```
003-E ORIGINAL SOURCE FILE SRCPRG STATUS nn ON operation
```

SRCPRG is the external name of the Cobol program to be tested. The message means an I/O statement returned an unexpected FILE STATUS code.

```
004-E UNIT TEST FILE UTESTS NOT FOUND
```

UTESTS is the external name of the file containing the unit test cases. The message means the file was not found on OPEN. The OPEN statement returned FILE STATUS 35.

```
005-E UNIT TEST FILE UTESTS CAN'T BE OPENED FOR INPUT
```

UTESTS is the external name of the file containing the unit test cases. The message means the precompiler does not have 'read' permission on the file. The OPEN statement returned FILE STATUS 37.

```
006-E UNIT TEST FILE UTESTS STATUS nn ON operation
```

UTESTS is the external name of the file containing the unit test cases. The message means an I/O statement returned an unexpected FILE STATUS code.

```
007-E UNABLE TO PARSE MOCK STATEMENT (UNIT TEST FILE UTESTS)
    MOCK FILE filename
      ON operation
      RETURN [IS] record | STATUS [IS] status
    END-MOCK
```

A MOCK specification in the UTESTS file (unit test definitions) is formatted incorrectly.

```
008-E UNABLE TO PARSE VERIFY STATEMENT (UNIT TEST FILE UTESTS)
    VERIFY mock-type mock-ident-values HAPPENED count TIME[S]
Examples:
    VERIFY FILE INPUT-FILE OPEN HAPPENED 3 TIMES
    VERIFY FILE INPUT-FILE OPEN HAPPENED ONCE
    VERIFY FILE INPUT-FILE OPEN NEVER HAPPENED
    VERIFY FILE INPUT-FILE OPEN HAPPENED AT LEAST ONCE
    VERIFY FILE INPUT-FILE READ HAPPENED NO MORE THAN 5 TIMES    
    VERIFY CICS READ DATASET(WS-FILENAME) RIDFLD(WS-KEY) INTO(WS-RECORD)
        HAPPENED ONCE
```

A VERIFY specification in the UTESTS file (unit test definitions) is formatted incorrectly.

```
009-W A FILE MOCK WAS SPECIFIED THAT DOESN'T MATCH ANY SELECT STATEMENT
    FILENAME: filename
    OPERATION: operation
```

A test case specifies a mock for a file that is not defined in the batch Cobol program under test. This is a warning-level message because this condition is normal when the developer is using test-first development. However, it can also be caused by mis-keying the filename in a MOCK specification.

```
010-E CONFIGURATION FILE UTSTCFG NOT FOUND            

```

UTSTCFG is the external name of the configuration file for the unit testing framework. The message means the file was not found on OPEN. The OPEN statement returned FILE STATUS 35.

```
011-E CONFIGURATION FILE UTSTCFG CAN'T BE OPENED FOR INPUT
```

UTSTCFG is the external name of the configuration file for the unit testing framework. The message means the precompiler does not have 'read' permission on the file. The OPEN statement returned FILE STATUS 37.

```
012-E CONFIGURATION FILE UTSTCFG STATUS nn ON operation
```

UTSTCFG is the external name of the configuration file for the unit testing framework. The message means an I/O statement returned an unexpected FILE STATUS code.

```
013-E TEST SOURCE FILE TESTPRG NOT FOUND            

```

TESTPRG is the external name of the test file that contains the original source plus the unit tests. The message means the file was not found on OPEN. The OPEN statement returned FILE STATUS 35.

```
014-E TEST SOURCE FILE TESTPRG CAN'T BE OPENED FOR OUTPUT
```

TESTPRG is the external name of the test file that contains the original source plus the unit tests. The message means the precompiler does not have 'write' permission on the file. The OPEN statement returned FILE STATUS 37.

```
015-E TEST SOURCE FILE TESTPRG STATUS nn ON operation
```

TESTPRG is the external name of the test file that contains the original source plus the unit tests. The message means an I/O statement returned an unexpected FILE STATUS code.

```
016-E UNABLE TO PARSE EXPECT STATEMENT (UNIT TEST FILE UTESTS)
SYNTAX IS:
    EXPECT [actual] TO BE [expected]
```

An EXPECT specification in the UTESTS file (unit test definitions) is formatted incorrectly.
