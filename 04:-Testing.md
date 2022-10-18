## Functional testing

For the functional testing we will create test cases for every use cases, to cover all the functionalities of our system. We will implement the tests based on the sequence diagrams, as they cover the possible logical execution traces, and function calls. The result of the behavior is also visible there, this way we can easily define the expected results, for the integration tests (and for the unit test as well, but we only discuss functional testing here). 
## Security testing
### Coding Standard
[Intellij default Java code style](https://www.jetbrains.com/help/idea/configuring-code-style.html#configure-code-style-schemes)

### Static Analyzers
- Java: Intellij built-in static analyzer, Sonarqube
- C++: Clang static analyzer

### Dynamic testing of CAFF Parser
- Fuzzing ([libfuzzer](https://github.com/google/fuzzing/blob/master/tutorial/libFuzzerTutorial.md))
- Memory leak analysis ([valgrind](https://valgrind.org/))
- Test cases handout