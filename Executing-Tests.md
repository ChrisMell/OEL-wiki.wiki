Execution of a test can be done with JUnit or Maven. This guide will show how to do both. 

### Execution with Maven
Using Maven, the tester can execute all tests simply by using the command:
```
mvn clean verify
```
If testing only a subset of test classes, you can add an environment variable to your maven command:
```
mvn clean -Dit.test=ExampleTestSuite verify
```
This mvn goal uses the [Maven Failsafe Plugin](http://maven.apache.org/surefire/maven-failsafe-plugin/) to select which tests to run. For more information about specifiying your test runners, visit the [Running a Single Test](https://maven.apache.org/surefire/maven-failsafe-plugin/examples/single-test.html) documentation for the maven failsafe plugin.
### Changing test configurations from Maven
In addition to specifying a specific test runner, the maven command also allows you to change other options such as the browser and the environment. This will override any configurations you have set in the serenity.properties file.
```
mvn clean -Dit.test=ExampleTestSuite -Denvironment=alpha -Dwebdriver.driver=edge
```

### Execution with JUnit in IntelliJ
IntelliJ makes it simple to execute your test runner using IntelliJ. Note that since the report generation is a maven goal, executing using IntelliJ will not give you reports. JUnit execution is best used for debugging purposes.

1. Open the framework code, and locate your test runners
![test tunners](https://github.com/ChrisMell/OEL-wiki/blob/main/images/excelMethods/execution/runners.png?raw=true)
2. Right-click on the test runner you want to execute to bring up a context menu.
3. Click on 'Run (TestSuiteName)'
![context window](https://github.com/ChrisMell/OEL-wiki/blob/main/images/excelMethods/execution/context.png?raw=true)
This will run your test class using JUnit.