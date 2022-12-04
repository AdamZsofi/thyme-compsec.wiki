# Static Tools: Sonarqube

Sonarqube is a static code analyzer which checks the code quality and security.
We used the Intellij IDEA plugin SonarLint.
The starting of this analyzer is quite trivial, we used this on the server code.
It found 84 issues, most of them are minor issues, like use a variable for a string instead of typing it twice or remove unused imports.
There were performance related issues too, like using string concatenation instead of formatters.
Many other errors were where it said that we should use a logger instead of `System.out` and `System.err`, or that we should not use generic wildcard types.