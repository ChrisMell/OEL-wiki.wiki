## Introduction 
### Test Automation Framework
 
oelTAF is a test automation framework (TAF) that leverages Serenity libraries, which allows for test cases to be quickly automated in a way that’s readable and business friendly. Testers can use a Maven command to run the test cases in Chrome, Firefox, and/or Edge browsers. The TAF also uses Jenkins server for automated deployment. 

### Serenity BDD
 
Serenity is a behavior driven development (BDD) library that offers several advantages for the test team. It contains built in libraries to handle common testing requirements, meaning most of the work of constructing the framework has already been done. It’s completely open source and has a dedicated and lively community of users that can provide answers to troubleshooting questions. Serenity comes with tools for documentation and generating detailed reports of the execution results. 
 
### Pre-Requisite Knowledge Resources 
[Java](https://www.w3schools.com/java/)

[Cucumber](https://cucumber.io/docs/guides/)

[Gherkin](https://cucumber.io/docs/gherkin/)

[Serenity](https://serenity-bdd.github.io/theserenitybook/latest/index.html)
 
## Getting Started 
1.	GitHub Account - The first step is to get a GitHub account to be added as a collaborator to the repository. To get a Github account navigate to https://github.com/signup
1.	Collaborator to DEL Florida - Once you have your GitHub account, request the owner of the DELFlorida account to add you as a collaborator. This will give access to the code, make changes to the repository and execute scripts
1.	Java Installation
The testers can download the JDK using the link below. The recommended version is Java 11.0.10, which can be found at [this link](https://jdk.java.net/archive/).
To setup the environment variables, follow the steps below:
    - Open “File Explorer” --> Right click “This PC” --> Click “Properties” --> Click “Advanced System 
Settings” --> Confirm elevation with credentials --> Click “Environment Variables” 
    - Add the following to your Path system variable if not present already (Left click “Path” --> click 
“Edit”) 
        - Java Bin folder – e.g: C:\Program Files\Java\jdk-11.0.10\bin 
        - Setup new system variables (Click “New”) 
        - JAVA_HOME: <path to your JDK folder containing bin> - e.g C:\Program Files\Java\jdk-11.0.10 
        - CLASSPATH: %JAVA_HOME%\lib\tools.jar (as is) 
1.	IntelliJ Installation 
https://www.jetbrains.com/idea/download/
1.	Downloading the repository 
https://github.com/donovanolivarez-ey/oelTAF - this is the link to Donovan’s project
 
## Framework Components - Main

### Overview
The main directory of the project contains core framework code used for the framework to function properly. Very rarely will classes in this section need to be changed unless you are adding new helper classes to support future tests. The table below describes what is found in each package. 


| Package | Description | Methods In This Package |
| ----------- | ----------- |-|
| java | Holds the core framework code, as well as two core java classes used during the maven build |PostExec.main(), PreExec.main()|
| resources | houses property files used for database connection | None |
| database |holds QueryOperation java interface, which is used when connecting to the database | QueryOperation.execute() (Note: Do not change this)|
| exception | Holds a custom exception class used when tests encounter a database connection error. Custom exceptions can be stored here in the future if necessary |None|
|framework.methods| Holds the ExcelMethods and MiscMethods classes, which has various custom methods used to read & write to excel for certain tests, and some miscellaneous methods used in the framework | getExcelMethods(), writeToExcel(), readFromExcel(), readFromExcelAtPath(), updateExcel(), combineObjectArray()
| helpers | Holds classes that serve to help core functions of the framework, and certain operations not related to specific tests.This includes classes such as the DbHelper, Constant, and PropertyReader | getSqlServerDatabaseConnection(),  executeQueryCommand(QueryOperation), closeConnection(), parsePageSource(), jsoupToXpath(Element), getReportFilePathProperty() |
 
## Framework Components - Test 
### Overview
 
The test directory of the project contains Java classes that have the page objects, steps for navigating the pages, and custom step definitions that can be referenced in the Gherkin.

| Package | Description |
| ----------- | ----------- |
| Coalition | This package contains Java classes for the custom step definitions, navigation steps, queries, page objects, and verify steps that are used for testing the coalition portal. |
| Provider | This package contains Java classes for the custom step definitions, navigation steps, constants, queries, page objects, data handlers, helpers, and verify steps that are used for testing the provider portal. | 
| Family | This package contains Java classes for the custom step definitions and page objects that are used for testing the family portal. |
| Definitions | This package contains a single Java class that has methods to get the actor and to set the stage. |
| di |This package contains Java classes that allow the tester to save data for the duration of the test. They use private variables to store the data and getter/setter methods to retrieve and modify the data. There are classes for the provider context, provider profile, director info, instructor info, database connection, and a VPK application |
| Login | This package contains Java classes that allow the tester to log in to the applications. There are classes for the step definitions, navigation steps, and page objects. |
| Pages | This package contains Java classes that allow the framework to navigate the web driver to certain pages. There are classes for all three application login pages and a navigation class. | 



## Executing Tests 
### Test Runner Setup 
Test runners are java unit test classes found in the src/test/java directory. They contain an empty class with two tags One is a **@RunWith(CucumberWithSerenity.class)** tag letting the program know which version of cucumber to use. The other is **@CucumberOptions()** which contains information about the tags that the specific test runner will target, any plugins used, the **gluecode** (step definitions), and the **feature** directory location where the feature files are located. There is a test runner for each iteration, the only difference in the files being the tags used. For example, the iteration 1 test runner uses the tag ‘@i1’.
### Features 
The feature files contain the scenarios written in Gherkin that contain the steps of the automated tests. Each step can be linked by cucumber tags to a step definition method, which can be found in one of the packages described in the ‘Framework Components – Test’ section of this document. The feature files can be found in the src/test/resources/features directory of the project. They are also further organized into folders by iteration.
### Tags and Test Runners 
Cucumber supports the use of tags to control which scenarios or feature files get run during an execution and which get ignored. Tags are located before the feature or scenario keywords in the gherkin and are indicated by the @ symbol before them, such as ‘@i1’ for example. Tags can be applied to both the entire feature and/or individual scenarios.
In this framework, each feature file can be grouped in only one iteration. Therefore, every feature is given a tag for the iteration that it was developed in that applies to the whole feature. Iteration 1 features all have the tag ‘@i1’ above the feature keyword.
### Test Execution - Update db.Properties 
Db.properties is a file that each user needs to create in the src/main/resources directory. It is a text file containing necessary parameters for accessing the database. Here are the parameters and their values:
| Parameter | Value |
| ----------- | ---------------- |
| databaseName | OELCore_Automation |
| username | [your username] |
| password | [your password] |

### Test Execution - Update serenity.properties 
Serenity.properties is a file in the src/test/resources directory containing Serenity’s system property defaults. This project uses the properties webdriver.driver, webdriver.autodownload, and serenity.step.delay. The user can manually change the values of these properties in order to change how the framework behaves during execution.
### Test Execution - Update output.properties 
Output.properties is a file in the src/test/resources directory that contains two properties called **report.location** and **local.report.location**. While both properties' values are by default blank, and replaced by an autogenerated directory at runtime, **Please refrain from editing** the local.report.location, as this property is used by the framework. You may change the report.location property if you prefer to have your test-output files generated at a different location. 
### Test Execution Steps (including Maven Goals) 
If the tester wants to run the tests for iteration 1 in the automation environment using Google Chrome, then the maven goal would be the following: 

mvn verify -Dit.test=Iteration1 -Denvironment=automation -Dwebdriver.driver=chrome -Dinjected.tags="browser:chrome" -DfailIfNoTests=false.

## Results and Artifacts 
### Location of results folder 
The output generated by the test can be found at the directory path, specified in the output.properties file, denoted by the local.report.location property. This folder containing the artifacts, results, and log, is named according to the date and timestamp of the test's execution.
### Artifacts Folder
This folder contains any files created during the course of a test. Examples of files that are found here include: downloaded files, data files, and office documents such as excel files. 
### Results Folder
Upon completion of a test suite, results are generated and saved in this folder.
These results can be retrieved by opening the index.html file, found therein. 
### Log Folder  
Contains the log files generated during the course of a test. Open these log files to view assertions, exceptions, endpoint contacts, database connections and other tasks related to the test execution.