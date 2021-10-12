

# Creating a Feature File
In the src/test/resources/features directory, navigate into the folder for the iteration you are working in and create a new file. Use the .feature extension when naming it. On the first line, add the tag for the iteration in the form `@i#`, where the # symbol is the iteration number. On the second line, write `Feature:` followed by a descriptive name of the feature file.

The file should look like this
```
@i#
Feature: Descriptive Name of the Feature File
```

## Background
The `Background` keyword can be added after the `Feature` keyword. It should be used when you have multiple scenarios in the same feature file and they all require the same steps to be run first before the rest of the test case can be executed. This is perfect for running your initialization steps, i.e. navigating to the web page and logging in.

The full background should look like this
```
Background: Initialize the Test Before the Scenario
    Given user does this first
    When user does this second
    Then user does this third
```

## Scenario
The `Scenario` keyword indicates the start of your test case. The gherkin steps go on the lines following this keyword.
```
Scenario: Descriptive Name
    Given user does this first
    When user does this second
    Then user does this third
```

## Scenario Outline
The `Scenario Outline` keyword is useful for building a scenario that is run multiple times in order to test multiple inputs instead of having multiple scenarios that are almost identical. For example, if you need to test multiple input/output pairs in the same application, a scenario outline would be ideal. Scenario outlines also need to have an `Examples` table at the end of the Gherkin steps that contain the names of the variables and the values you need for the test case.

Instead of having three scenarios like this:
```
Scenario: First Scenario
    Given user does this step
    When user uses value first
    Then user sees the result 1st

Scenario: Second Scenario
    Given user does this step
    When user uses value second
    Then user sees the result 2nd

Scenario: Third Scenario
    Given user does this step
    When user uses value third
    Then user sees the result 3rd
```
You can have one scenario outline like this:
```
Scenario Outline: Both Scenarios in One
    Given user does this step first
    When user uses value <parameter1>
    Then user sees the result <parameter2>
    Examples:
      |parameter1|parameter2|
      |  first   |   1st    |
      |  second  |   2nd    |
      |  third   |   3rd    |
```

# Creating a Step Definition File
In the src/test/java directory, create a new package if one is needed. Otherwise, you can work in a preexisting one.

## Adding a New Step Definition
Let's say you have a Gherkin step that says `Given user selects option buy` where _user_ is the name of the actor and _buy_ is a parameter you want to pass to the function. You can create a new step definition by hovering the mouse over the step and clicking on _Create step definition_ on the popup. From here, you can either create a new Java class file or add the step definition to a preexisting file.

![Create Step Definition](https://github.com/ChrisMell/OEL-wiki/blob/main/images/featurefiles/create_step_definition.png)

You should see a new Cucumber tag and Java function that looks like this.

![New Step Definition](https://github.com/ChrisMell/OEL-wiki/blob/main/images/featurefiles/new_step_definition.png)

Next, you need to modify the Cucumber tag to look for parameters and pass them to the function. Replace the word _user_ with `{actor}` and the word _buy_ with `{word}`. You'll also need to add the parameters to the function as well. As a convention, all functions should at least have an actor parameter even if it's not used in the Java code. You can optionally change the function name at this point.

Your Cucumber tag and Java function should look something like this.
```
@Given("{actor} selects option {word}")
public void selectsOption(Actor actor, String option) {
}
```
After you make this change, IntelliJ should automatically highlight the parameters in the Gherkin step.

![Finished Step Definition](https://github.com/ChrisMell/OEL-wiki/blob/main/images/featurefiles/finished_step_definition.png)

At this point, you can begin working on adding the Java code to perform the step. The next section will provide action steps unique to Serenity that you are likely to use.

### Common Serenity Action Steps
This page has common tools included in Serenity libraries which will be useful for automating the test cases. More information on these tools can be found on the [Serenity BDD Book](https://serenity-bdd.github.io/theserenitybook/latest/screenplay-selenium-tasks.html).

#### Click
Use this library to click on elements which are clickable such as buttons and dropdowns.
```
Click.on(PackageObjects.PAGEOBJECT_TARGET_VARIABLE)
```
More information on clicking can be found [here](https://serenity-bdd.github.io/theserenitybook/latest/screenplay-selenium-tasks.html#_clicking_on_an_element).

#### Enter
Use this library to type a value into a text field. A general example looks like this
```
Enter.theValue("Text").into(PackageObjects.PAGEOBJECT_TARGET_VARIABLE)
```
More information on entering text can be found [here](https://serenity-bdd.github.io/theserenitybook/latest/screenplay-selenium-tasks.html#_typing_values_into_fields).

#### SelectFromOptions
Use this to open a dropdown menu and make a selection.
```
SelectFromOptions.byVisibleText("Text").from(PackageObjects.PAGEOBJECT_TARGET_VARIABLE)
```
Note that dropdowns can be be tricky. More information on working with dropdowns can be found [here](https://serenity-bdd.github.io/theserenitybook/latest/screenplay-selenium-tasks.html#_working_with_dropdowns).

#### Ensure
Use this to perform fluent assertions whenever a particular value needs to be verified.
```
Ensure.that(PackageObjects.PAGEOBJECT_TARGET_VARIABLE).isDisplayed()
```
You will need to include `import static net.serenitybdd.screenplay.matchers.WebElementStateMatchers.*;` so the isDisplayed() method works.
More methods for Serenity ensure can be found [here](https://serenity-bdd.github.io/theserenitybook/latest/serenity-screenplay-ensure.html).

#### WaitUntil
Use this to add an implicit wait for when you want the test execution to wait for a certain property to be true.
```
WaitUntil.the(PackageObjects.PAGEOBJECT_TARGET_VARIABLE, isClickable())
```
You will need to include `import static net.serenitybdd.screenplay.matchers.WebElementStateMatchers.*;` so the isClickable() method works.
More information on waits can be found [here](https://serenity-bdd.github.io/theserenitybook/latest/screenplay-selenium-tasks.html#_performing_waits).