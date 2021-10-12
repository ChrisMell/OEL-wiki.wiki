## Execution Components
In order to successfully execute tests, several classes and files must be created, properly placed, and correctly linked to each other.
The following sections describe each component in the abovementioned arrangement, and how they connect with each other to facilitate a successful test execution.

### Features 
The feature files contain the scenarios written in Gherkin (plain English), that contain the steps of the automated tests. 

![](https://raw.githubusercontent.com/ChrisMell/OEL-wiki/main/images/execution/execution2.png)

Each step can be linked by Cucumber tags (given, when, then), to a step definition method, which can be found in one of the packages described in the [Framework Components - Test](https://github.com/ChrisMell/OEL-wiki/wiki/Framework#framework-components---test) section of this document. 

![](https://github.com/ChrisMell/OEL-wiki/blob/main/images/execution/execution3.png)

The feature files can be found in the **src/test/resources/features** directory of the project. They are also further organized into folders by iteration.

For information on how to create a feature file, please refer to the section entitled: [Create a Feature File](https://github.com/ChrisMell/OEL-wiki/wiki/Feature-Files,-Scenarios,-and-Step-Definitions#creating-a-feature-file).

### Test Step Definitions
If the test step in the feature file is a chassis, the corresponding test step definition, found in a separate class, is the steering column, braking system, and internal wiring.

Whereas the test step in the feature indicates in plain English, the tasks expected to be performed, the test step definition contains the code that will perform those tasks within the environment. 

![](https://raw.githubusercontent.com/ChrisMell/OEL-wiki/main/images/execution/execution4.png)

Once the step in the feature file is syntactically matched with the Cucumber tag above the step definition's method signature, in the step definition file, the code within the step definition will execute, during runtime.

Please refer to the [Create a Step Definition File](https://github.com/ChrisMell/OEL-wiki/wiki/Feature-Files,-Scenarios,-and-Step-Definitions#creating-a-step-definition-file) section, for information on how to create such step definitions.

### Tags and Test Runners 
Cucumber supports the use of tags to control which scenarios or feature files get run during an execution and which get ignored. Tags are located before the feature or scenario keywords in the Gherkin (plain English/business language), and are indicated by the @ symbol before them, such as ‘@i1’ for example. Tags can be applied to both the entire feature and/or individual scenarios.

In this framework, each feature file can be grouped in only one iteration. Therefore, every feature is given a tag for the iteration that it was developed in that applies to the whole feature. Iteration 1 features all have the tag ‘@i1’ above the feature keyword.

 
### Test Runner Setup 
Test runners are java unit test classes that connect other requisite components of the test framework together to execute the test. 
 
![Test runner and directory location](https://raw.githubusercontent.com/ChrisMell/OEL-wiki/main/images/execution/execution11.png)

They are simple classes, located in the **src/test/java** directory, that the tester creates by entering the following tags:

**@RunWith(CucumberWithSerenity.class)** - informs the program of which version of cucumber to use.
 
**@CucumberOptions()** - contains the following information: 
* **tags** - These pieces of text correspond to features and scenarios, in the feature file, that the test runner is specified to run.
* **plugins** - any plugins used in the framework
* **gluecode** - points to the folders within the project directory that contain the step definitions, used in the target test.
* **feature** - points to the folders within the project directory that contain the feature files, used in the target test. 

There is a test runner for each iteration, the only difference in the files being the tags used. For example, the iteration 1 test runner uses the tag ‘@i1’.



### db.Properties 
db.properties is a file that each user needs to create in the src/main/resources directory. It is a text file containing necessary parameters for accessing the database. Here are the parameters and their values:
| Parameter | Value |
| ----------- | ---------------- |
| databaseName | OELCore_Automation |
| username | [your username] |
| password | [your password] |

### serenity.properties 
Serenity.properties is a file in the **src/test/resources** directory containing Serenity’s system property defaults. 

This project uses the following properties:

| Property | Value | Usage |
| ----------- | -------- | ---------------- |
| _Webdriver Properties_ |  | |
| webdriver.driver | Firefox, chrome or edge | Determine the browser the tests need to be executed on |
| webdriver.autodownload | True | Prevents the download popup when performing download actions | 
| _Timeout Properties (milliseconds)_ |  | |
| Timeouts.implicitlywait | 10000 | Implicit Waits are used to ensure that Serenity does not fail a test if a web element is not immediately present on the page when you first try to use it |
| Fluentwait| 10000 |  Fluent Waits make Serenity wait for an element that is already present on the page to become visible or enabled, before interacting with it. |
| serenity.step.delay | 50 | Time to wait for before executing steps |
| _Screen Properties_ |  | |
| Take.screenshots | Refer usage column for information | Set this property to have more finer control on how screenshots are taken, default is serenity.take.screenshots=BEFORE_AND_AFTER_EACH_STEP This property can take the following values: |
|  |  | FOR_EACH_ACTION: Saves a screenshot at every web element action (like click(), typeAndEnter(), type(), typeAndTab() etc.). |
|  |  | BEFORE_AND_AFTER_EACH_STEP: Saves a screenshot before and after every step. |
|  |  | AFTER_EACH_STEP: Saves a screenshot after every step |
|  |  | FOR_FAILURES: Saves screenshots only for failing steps. |
|  |  | DISABLED: Doesn’t save screenshots for any steps. |
| Browser.maximized | True | Opens browser in maximized mode |
| _Browser Preferences_ |  | |
| Chrome.switches | Refer usage column for info | Different preferences Chrome needs to be launched with |
| Firefox.preferences | Refer usage column for info | Used specifically in this implementation to supress popup windows in Firefox, on clicking Download links for docx and xlsx files |
| _Environment Properties_ |  | |
| Default.webdriver.base.url | [Any URL] | Default URL if a specific URL is not specified. Not specifically used for this implementation |
| All.coalitionservices.home | Coalition Services Homepage URL | Currently points to automation environment |
| All.Family.login | Family Services Homepage URL | Currently points to automation environment |
| All.Provider.login | Provider Services Homepage URL | Currently points to automation environment |

The user can open the file, and manually change the values of these properties in order to affect the way that the framework handles different types of circumstances that may arise, during execution. Such issues may include delayed loading times, download pop up boxes that impede test progress, or the overall reaction time of the application, as the test traverses it, through its transitions from one step to another.

![](https://raw.githubusercontent.com/ChrisMell/OEL-wiki/main/images/execution/execution5.png)

### output.properties 
Output.properties is a file in the **src/test/resources** directory that contains two properties called **report.location** and **local.report.location**.

![](https://raw.githubusercontent.com/ChrisMell/OEL-wiki/main/images/execution/execution66.png)

While both properties' values are by default blank, and replaced by an autogenerated directory at runtime, **Please refrain from editing** the local.report.location, as this property is used by the framework. You may change the report.location property if you prefer to have your test-output files generated at a different location.

 
### Test Execution Steps (including Maven Goals) 
If the tester wants to run the tests for iteration 1 in the automation environment using Google Chrome, then the maven goal would be the following: 
```
mvn verify -Dit.test=Iteration1 -Denvironment=automation -Dwebdriver.driver=chrome -Dinjected.tags="browser:chrome" -DfailIfNoTests=false.
```
## Results and Artifacts 
### Location of results folder 
The output generated by the test can be found at the directory path, specified in the output.properties file, denoted by the local.report.location property. This folder containing the artifacts, results, and log, is named according to the date and timestamp of the test's execution:

![](https://raw.githubusercontent.com/ChrisMell/OEL-wiki/main/images/execution/execution7.png)

### Artifacts Folder
This folder contains any files created during the course of a test. Examples of files that are found here include: downloaded files, data files, and office documents such as excel files. 
### Results Folder
Upon completion of a test suite, results are generated and saved in this folder.
These results can be retrieved by opening the index.html file, found therein. 
### Log Folder  
Contains the log files generated during the course of a test. Open these log files to view assertions, exceptions, endpoint contacts, database connections and other tasks related to the test execution.