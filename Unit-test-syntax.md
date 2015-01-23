Unit test cases are defined in a text file using a Cobol-like syntax. Cobol statements can be embedded in the test cases as appropriate. The precompiler will copy the program under test to a temporary source file and merge the test cases into the copy. 

General structure of a unit test file:

```
TESTSUITE 'description'

BEFORE-EACH
   _Cobol statements_
END-BEFORE

AFTER-EACH
   _Cobol statements_
END-AFTER

TESTCASE 'description'
    MOCK ... END-MOCK
    _Cobol statements_
    EXPECT fieldname TO BE value
    VERIFY mock HAPPENED n TIMES | VERIFY mock HAPPENED ONCE | VERIFY mock NEVER HAPPENED

TESTCASE 'description'
    etc.
```

### Alphabetical list of keywords

#### AFTER-EACH


Cobol statements that you want to be executed after each TESTCASE (common teardown).

Example:

```
    AFTER-EACH
        MOVE SPACES TO WS-WORK-AREA
        MOVE ZERO TO WS-COUNTER
    END-AFTER
```

#### BEFORE-EACH

Cobol statements that you want to be executed before each TESTCASE (common setup).

Example:

```
    BEFORE-EACH
        INITIALIZE WS-FLAGS
        MOVE SPACES TO WS-TEMP-RECORD-AREA
    END-BEFORE
```

#### EXPECT

Assert a result.

Example:
```
    EXPECT WS-ACCOUNT-STATUS TO BE 'ACTIVE'
```

#### MOCK

Declare a mock for an external resource.

Examples:

```
    MOCK FILE INVOICE-FILE 
        ON OPEN STATUS IS OK
    END-MOCK
    MOCK FILE INVOICE-FILE
        ON READ RECORD IS 'ABCDEFGHIJKLMNOP'
    END-MOCK
```

#### TESTCASE

Marks the beginning of a test case and provides a description for the test case.

Example:

```
    TESTCASE 'It calculates the extended price for a line item'
```

#### TESTSUITE

Provides a description for a set of unit test cases.

Example:

```
    TESTSUITE 'Unit tests for the invoice preparation program'
```

#### VERIFY

Asserts that a MOCK was accessed a given number of times during the test run.

Examples:

```
VERIFY FILE INVOICE-FILE READ HAPPENED 24 TIMES
VERIFY FILE INVOICE-FILE OPEN HAPPENED ONCE
VERIFY FILE ERROR-LOG WRITE NEVER HAPPENED
```    
