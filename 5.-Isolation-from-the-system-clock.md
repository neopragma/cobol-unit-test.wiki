There is often a need to set up test cases that depend on a specific date and time. When the code under test obtains the current date and time from the system, these tests are fragile because the date and time values will be different in each run. We need a way to set a specific system date and time so that the test cases will be repeatable. This is true for all programming languages, and is not a unique issue for testing Cobol programs.

For any programming language, it is common practice to refactor the production code so that it is possible to inject a specific date and time for the purpose of automated testing. We can do the same with Cobol programs.

Cobol applications may use any of several mechanisms to obtain the system date time or a run date from the runtime environment, including JCL statements, SYSIN, or an environment variable. To support isolation from the system date and time, we need to refactor the Cobol program we wish to test in the following ways:

* Code that references the system date and time (or run date) is isolated in a separate paragraph. Wherever the code had referenced the system date and time, it performs that paragraph instead.
* Add a working storage variable to control whether the date and time code actually sets the value from the system, or uses the values that are already present in WORKING-STORAGE. These fields can then be set by unit test code.

There are several different ways programmers can obtain date and time values from the system. For new code, it's preferable to use the [_intrinsic functions_](http://www-01.ibm.com/support/knowledgecenter/SSAE4W_7.1.0/com.ibm.etools.iseries.langref.doc/c0925395577.htm) to obtain date and time values. In older legacy code, you will find various forms of the ACCEPT statement. For that reason, it isn't practical to write a one-size-fits-all parser to replace such code with alternative testable code. On a case by case basis, we have to write unit test code that sets the appropriate values in WORKING-STORAGE for each particular Cobol program we want to test. Mechanisms to obtain date and time values include:

* ```MOVE FUNCTION CURRENT-DATE to [variable]```
* ```MOVE FUNCTION SECONDS-PAST-MIDNIGHT to [variable]```
* ```ACCEPT [variable] FROM DATE```
* ```ACCEPT [variable] FROM DATE YYYYMMDD```
* ```ACCEPT [variable] FROM DAY```
* ```ACCEPT [variable] FROM DAY YYYYMMDD```
* ```ACCEPT [variable] FROM DAY-OF-WEEK```
* ```ACCEPT [variable] FROM TIME```

We can refactor code that uses these mechanisms to perform a separate paragraph instead, like this:

```
      *    (original)
           ACCEPT [variable] FROM DATE YYYYMMDD

      *    (refactored)
           PERFORM GET-CURRENT-DATE
    . . .
       GET-CURRENT-DATE.
           MOVE FUNCTION CURRENT-DATE TO WS-CURRENT-DATE-FIELDS
           .
```

Coded this way, the program will still obtain the system date every time the paragraph is called. If we add a Working Storage item to control this, we can modify the code like so:

```
       01  FILLER                PIC X VALUE 'Y'.
           88  SET-CURRENT-DATE        VALUE 'Y'.
           88  DO-NOT-SET-CURRENT-DATE VALUE 'N'. 
    . . .
       GET-CURRENT-DATE.
           IF  SET-CURRENT-DATE
               MOVE FUNCTION CURRENT-DATE TO WS-CURRENT-DATE-FIELDS
           END-IF
           .
```

Now our unit test code can set up the preconditions for a date/time-dependent test case by setting the current date and time fields in Working Storage to whatever values we want. This means our test will be _repeatable_, an absolute requirement for reliable automated tests. 
