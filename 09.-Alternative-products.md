### COBOL UNIT

This is an open source project that appears to have changed ownership at least a couple of times. There are no files to download from SourceForge, so we could assess the product only by reading its documentation. It appears to be designed to test entire Cobol programs that are written as callable subprograms. It is necessary to call the program under test, passing arguments to it, and then to check the returned values. To assert results, one must call the COBOL UNIT framework to ask it to perform assertions. The available assertions are equality for character data and equality for numeric data. Apparently, that's all it can do. Looks pretty clunky to use. It's unclear how active the project is. 

Links

* [COBOL UNIT at SourceForge](http://cobolunit.sourceforge.net/)
* [COBOL UNIT at Google Sites](https://sites.google.com/site/cobolunit/)
* [Tutorial on Google Code](https://sites.google.com/site/cobolunit/)

### Z390 Portable Mainframe Assembler and Emulator

This is an open source project maintained by a group of extremely knowledgeable, long-time mainframe experts. The emulator is written in Java, and emulates the machine instruction set. The assembler is very good. Unfortunately, the zCOBOL support is not fully baked, and proved to be unsuitable for our needs. 

The emulator project team ultimately wants to have working versions of CICS and working VSAM support as well as full support for zCOBOL and assembly language programming. Our goal is not to have these zOS facilities actually working under emulation, but rather to mock or stub them to enable isolated unit testing. To achieve seamless compatibility between on-platform and off-platform environments, the emulator seemed to be a good choice as the base platform for the unit test framework. This didn't prove out, however. We switched to GNU Cobol. But this is still a very interesting project in its own right. In fact, we used it to build [a unit test framework for mainframe assembly language](https://github.com/neopragma/z390-assembly-unit-test). Great fun. Probably a limited market.

* [Z390 Portable Mainframe Assembler and Emulator](www.z390.org)

### JUnit on zOS Unix System Services

Unix System Services (USS) is an integral part of zOS. It is a certified UNIX implementation, and enables us to use Unix and traditional mainframe tools together. IBM provides an implementation of the Java language on this platform. You can install any Java jars in the USS environment and use them. This means you could install JUnit on the mainframe. IBM-supplied jars provide access to mainframe resources such as VSAM and DB2, so you can write JUnit tests that exercise any mainframe program and manipulate any mainframe resources. This does not quite provide the fine-grained level of testing of Cobol programs as it would do for Java programs. Because it runs on-platform, running a large number of test cases under USS may potentially affect other workloads on the machine.

In addition, the majority of Cobol programmers never look at the USS "side" of the machine, although they have access to it by default. To them, it is a strange and foreign thing. They are unlikely to make much use of it to support automated testing of Cobol applications, because doing so requires a person to be pretty familiar with Java as well as Cobol, and with Unix as well as MVS. "Extra" work is required to make this approach viable.

* [IBM Unix System Services](http://www-03.ibm.com/systems/z/os/zos/features/unix/)


### Enterprise-class tools

#### IBM

IBM's Rational Development and Test Environment (RD&T) comprises a very interesting and useful collection of tools built by IBM and/or acquired through purchases. The environment can support any sort of manual or automated testing from the integration level upward, and has facilities for virtualizing a range of services such as MQ Series queues, CICS LINKs, VSAM accesses, and DB2 calls. 

This toolset includes a unit testing framework called zUnit, based on the xUnit architecture familiar to Java, C#, Python, and Smalltalk developers. While zUnit is a good implementation of xUnit for zOS, there are a few issues with it. First, the xUnit approach is intuitive to object-oriented programmers, but is foreign to mainframe programmers who are accustomed to procedural languages. Cobol programmers may reject the tool because it feels strange to them. The result is likely to be that development teams forego automated unit testing altogether, which defeats the purpose of obtaining the tool.

Second, in order to force-fit the xUnit architecture into the zOS world, IBM implemented different aspects of functionality as separate modules. Test programs call various modules to invoke different functions of the test framework, such as setting up a test, running a test, asserting results, and tearing down a test. Conceptually, these calls are equivalent to calling the functions or methods of any other xUnit-based tool. However, in the zOS environment, structuring test cases around a series of calls is somewhat clumsy. The developer must write four programs just to implement a unit test case. The programs set entry point addresses and manipulate an arcane set of function arguments. The framework, in turn, calls the test programs at certain points. The result is test code whose purpose is not immediately obvious, and a tool that many would find too cumbersome to be valuable. To their credit, IBM are attempting to mitigate the difficulty of using zUnit by developing GUI-based wizards that hide some of the underlying complexity of the framework. The downside of this approach is that the need for a special IDE and GUI-based wizards adds even more complexity to the tool.

In addition, these tools are not designed to enable programmers to work on their code in isolation. They require connectivity to servers, such as an RD&T server and possibly a Greenhat server to support service virtualization. 

* [Rational Development and Test Environment](http://www-03.ibm.com/software/products/en/ratideveandtestenviforsystz)

#### Compuware

Compuware's Hiperstation is another enterprise-class alternative that supports integration and performance test automation. It also offers some security-related test features. 

* [Compuware Hiperstation](http://www.compuware.com/en_us/mainframe-solutions/products/hiperstation-automated-mainframe-testing.html)

#### Computer Associates

CA Service Virtualization, formerly called LISA, can virtualize many well-known protocols. It is also customizable, so that customers can add support for special protocols. 

* [CA Technologies LISA](http://www.ca.com/us/~/media/Files/ProductBriefs/ITKO-CALISA-ServiceVirtualization-DS-Feb2012.PDF)

These tools, and possibly others competing in the same space, are useful for large-scale automated testing - system testing, integration testing, end-to-end functional testing, etc. Our goal in this project is to support fine-grained unit testing for Cobol, as well as enabling developers to work off-platform with no network dependencies. Enterprise-class tools are designed to operate within an IT shop. They do not operate in an isolated mode that a developer could use on his/her laptop.