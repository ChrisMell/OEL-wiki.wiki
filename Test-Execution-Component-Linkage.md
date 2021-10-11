## Execution Components
In order to successfully execute tests, several classes and files must be created, properly placed, and correctly linked to each other.
The following sections describes each component in the abovementioned arrangement, and how they connect with each other to facilitate a successful test execution.
 
### Test Runner Setup 
Test runners are java unit test classes that connect other requisite components of the test framework together to execute the test. 
 
![Test runner and directory location](https://raw.githubusercontent.com/ChrisMell/OEL-wiki/main/images/execution/execution11.png)

They are simple classes, located in the **src/test/java directory**, that the tester creates by entering the following tags:

**@RunWith(CucumberWithSerenity.class)** - informs the program of which version of cucumber to use.
 
**@CucumberOptions()** - contains the following information: 
* **tags** - These pieces of text correspond to features and scenarios, in the feature file, that the test runner is specified to run.
* **plugins** - any plugins used in the framework
* **gluecode** - points to the folders within the project directory that contain the step definitions, used in the target test.
* **feature** - points to the folders within the project directory that contain the feature files, used in the target test. 

There is a test runner for each iteration, the only difference in the files being the tags used. For example, the iteration 1 test runner uses the tag ‘@i1’.

### Tags and Test Runners 
Cucumber supports the use of tags to control which scenarios or feature files get run during an execution and which get ignored. Tags are located before the feature or scenario keywords in the gherkin and are indicated by the @ symbol before them, such as ‘@i1’ for example. Tags can be applied to both the entire feature and/or individual scenarios.


In this framework, each feature file can be grouped in only one iteration. Therefore, every feature is given a tag for the iteration that it was developed in that applies to the whole feature. Iteration 1 features all have the tag ‘@i1’ above the feature keyword.


### Features 
The feature files contain the scenarios written in Gherkin that contain the steps of the automated tests. 

![](https://raw.githubusercontent.com/ChrisMell/OEL-wiki/main/images/execution/execution2.png)

Each step can be linked by cucumber tags (given, when, then), to a step definition method, which can be found in one of the packages described in the ‘_Framework Components – Test_’ section of this document. 

![](https://github.com/ChrisMell/OEL-wiki/blob/main/images/execution/execution3.png)

The feature files can be found in the **src/test/resources/features** directory of the project. They are also further organized into folders by iteration.

### Creating a Feature
1. Right-click the folder, within the features directory mentioned above, and select new file.

2. Give the file a name, and be sure to enter the '.feature' extension at the end of it, so that Serenity/Selenium will recognize it as a feature file.

3. Enter a tag name at the top of the newly-created file, beginning with the @ symbol, to be referenced by the Test Runner later, when the test is executed.

4. On the line below the tag name, Enter the feature name.

5. The following step is optional: you may create a background, which consists of steps that will run before the steps listed in the Scenario; conversely, you may leave the background out of the feature file, and the steps in the Scenario alone will run, without consequence.

6. Create a scenario, with a tag name to be referenced by the test runner, again.
 
7. write out the steps intended to be performed during the test execution.

note: 
* Each Gherkin step, written within the Scenario or background must be prefixed by a Gherkin step tag (which is not the same as a Test Runner tag): 'given,' 'when,' 'then.'
* Each test step must match a step definition method located in the step definition file (to be shown in the next section).

### Test Step Definitions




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
```
mvn verify -Dit.test=Iteration1 -Denvironment=automation -Dwebdriver.driver=chrome -Dinjected.tags="browser:chrome" -DfailIfNoTests=false.
```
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