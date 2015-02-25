In March, 2011, one Paul Russell posted [a question on stackoverflow](http://stackoverflow.com/questions/5502850/is-there-a-workable-approach-to-use-test-driven-development-in-a-cobol-applicati) inquiring about practical unit testing tools for mainframe Cobol applications. He proposed a list of functional requirements for such a tool. 

This project is not based on Russell's list of requirements. We discovered the Stackoverflow post after this project was underway. It was interesting to see that others have been thinking along similar lines about this problem. Here are Russell's requirements, with our comments relating the requirements to this project.

* Must allow an integration test to exercise an entire cobol program.

It's pretty easy to set up integration tests without any need for an additional testing framework, both on-platform and off-platform. Automated integration testing is definitely desirable, but we don't think there is a need for the unit testing framework to support it explicitly. On-platform, it's straightforward to set up test jobs that prepare expected output files using IBM utilities and/or Rexx, Sas, EasyTrieve, etc., and to compare actual and expected output files using SuperC, other utilities, or custom programs. Off-platform, it's equally straightforward to set up expected output files and to run integration-level tests using a *nix shell language or Windows .bat files. Test output that goes to standard output (via Cobol DISPLAY) can be redirected to a file using a DD statement on-platform, or command-line redirection off-platform, to provide simple reporting. 

* Must allow tests to self-certify their results (i.e. make assertions a la xUnit)

The precompiler recognizes the keyword EXPECT and substitutes code to perform a standard paragraph, UT-ASSERT-EQUAL, that compares the actual and expected values. Additional variants of EXPECT may be supported in future versions.

For example, when the precompiler encounters this statement:

```
           EXPECT WS-RESULT-FIELD TO BE 'DESIRED VALUE'
```

it substitutes the following source statements:

```
           MOVE WS-RESULT-FIELD TO UT-ACTUAL
           MOVE 'DESIRED VALUE' TO UT-EXPECTED
           PERFORM UT-ASSERT-EQUAL
```

The UT-ASSERT-EQUAL paragraph is included in the test program by the precompiler.

* Must support both batch mode and CICS cobol.

The tool currently supports mocking of batch file accesses and EXEC CICS commands. The plan is to add support for mocking CALL statements, PERFORM statements, and EXEC SQL commands. There is also intent to add syntactic sugar, after basic functionality is in place. For example, it would be convenient to write something like RAISE TRANSIDERR instead of MOVE 28 TO DFHEIBRESP. This would also make the test cases more self-describing.

* Should allow a unit test to exercise individual paragraphs within a cobol program by manipulating working storage before/after invoking the code under test.

This was the primary driving factor in starting the project. We are not aware of any other Cobol unit testing framework that supports this. 

* Should provide an ability to automatically execute a series of tests (suite) and report on the overall result.

Automatic execution of test suites is not usually included directly in a unit testing framework. It's easy enough to script a series of test runs using a *nix shell script, Windows .bat file, Rexx, Sas, or plain old JCL. Jobstreams, shell scripts, and Windows batch files can be triggered from a Continuous Integration server. Direct support for automated execution is out of scope for this project.

* Should support the use of test data fixtures that are set up before a test and torn down afterwards.

This sort of functionality is supported by the BEFORE-EACH and AFTER-EACH keywords. You can use these to specify Cobol statements that you want to be executed before and after each test case. 

We adhere to the definition of _unit test_ published by Michael Feathers in 2005, in [this writeup](http://www.artima.com/weblogs/viewpost.jsp?thread=126923). Based on that definition, there is no need to support external data setup because a unit test does not touch the filesystem. Tests at higher levels of abstraction than the "unit" level may depend on external data sources, but this framework is limited to unit testing only.

* Should cleanly separate test from production code.

One of the design goals of this project is to leave the production code completely untouched. We do this by running a precompiler that copies the program under test and inserts the unit test cases into the source of the copy. Unit tests are executed by running the copy of the program under test.

* Should offer a typical test to production code ratio of circa 1:1 (i.e. writing tests shouldn't multiply the amount of code written by so much that the overall cost of maintenance goes up instead of down)

The test to production code ratio is up to the developer, and is not a feature of the testing framework (for _any_ testing framework). In general, people do write more test code than production code because there must be one test case for each path through any given routine. A ratio of 1:1 _could_ be a red flag indicating inadequate test coverage, but this is contextual.

* Should not require COBOL developers to learn another programming language, unless this conflicts directly with the above requirement.

One of the design goals of this project is to allow unit test code to be written in plain vanilla Cobol. The precompiler inserts code into the test copy of the program under test automatically, so that the developer need not be concerned with the underlying implementation details.

* Could support code coverage reporting.

We have not considered this feature up to now, but it is worth thinking about.

* Could encourage [the] adoption of different design patterns within the code itself in order to make code easier to test.

In early use of pre-alpha versions, we noticed immediately that people tended to structure their production code more cleanly when they used the framework for test-first development. We think this is a characteristic of the test-driven approach rather than a feature of testing frameworks.
