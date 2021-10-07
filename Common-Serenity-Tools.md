# Common Serenity Action Steps
This page has common tools included in Serenity libraries which will be useful for automating the test cases. More information on these tools can be found on the [Serenity BDD Book](https://serenity-bdd.github.io/theserenitybook/latest/screenplay-selenium-tasks.html).

#### Click
Use this library to click on elements which are clickable such as buttons and dropdowns.
```
Click.on(PackageObjects.PAGEOBJECT_TARGET_VARIABLE)
```

#### Enter
Use this library to type a value into a text field. A general example looks like this
```
Enter.theValue("Text").into(PackageObjects.PAGEOBJECT_TARGET_VARIABLE)
```

#### SelectFromOptions
Use this to open a dropdown menu and make a selection.
```
SelectFromOptions.byVisibleText("Text").from(PackageObjects.PAGEOBJECT_TARGET_VARIABLE)
```
Note that dropdowns can be be tricky.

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