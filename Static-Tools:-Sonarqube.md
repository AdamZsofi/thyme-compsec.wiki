## Static code analysis
Static code analysis is a method of examining the source code of a program or application without executing it. The goal of static code analysis is to identify potential bugs or security vulnerabilities in the code, as well as to check for compliance with coding standards and best practices.


# Static Tools: Sonarqube

Sonarqube is a static code analyzer which checks the code quality and security.
We used the Intellij IDEA plugin SonarLint.
The starting of this analyzer is quite trivial, we used this on the server code.
It found 129 issues and eliminated more than half of them. The remaining 64 issues could also be ereased, but we considered them less important. Most of the issues are minor code smell, like using the same string literal multiple times, instead of using it as a variable or unused/duplicated imports.
There were performance-related issues too, like using string concatenation instead of formatters.
Many other errors were where it said that we should use a logger instead of `System.out` and `System.err`, or that we should not use generic wildcard types.

![sonarlint](https://user-images.githubusercontent.com/37505930/205514199-99b44dd3-069c-4956-b56e-51ad31affde6.jpg)
