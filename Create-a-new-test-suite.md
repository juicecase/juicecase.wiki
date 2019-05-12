To create a new test suite, make a new project (Class library) and reference `JuiceCase.Framework`.

# Use cases

A use case is a class that contains steps to test a real-life use case of the AUT.

To create a use case, create a new class and assign the `[UseCase]` attribute:

```namespace MyTestSuite
{
  using JuiceCase.Framework.Attributes

  [UseCase("My first use case")]
  public class My_First_UseCase
  {
    // Steps go here
  }
}
```

## Test steps

Every `[UseCase]` consists of at least one step, which is implemented as a method of the use case class. There are three different types of test steps:

* **SetUp** steps are executed first and prepare the use case execution.
* **TestStep** is an actual test step
* **TearDown** steps are executed at the end to remove any changes made by the previous steps (e.g. delete files or undo configuration changes)

You can define as many test steps of each kind as you want - but you don't have to create a step for every type.

To ensure that they are executed in the correct order, you can supply a order number:

```namespace MyTestSuite
{
  using JuiceCase.Framework.Attributes

  [UseCase("My first use case")]
  public class My_First_UseCase
  {
    [SetUp(1)]
    public void First_SetUp_Step();
    [SetUp(2)
    public void Second_SetUp_Step();
   
    [TestStep(1)]
    public void DoSomething();
    [TestStep(2)]
    public void DoSomethingElse();

    [TearDown]
    public void TearDownStep();
  }
}
```

This use case would be executed in this order:

* First_SetUp_Step
* Second_SetUp_Step
* DoSomething
* DoSomethingElse
* TearDownStep

## A word on TearDown steps

If a `[SetUp]` or `[TestStep]` step fail, further execution of steps in the use case stops. However, all `[TearDown]` steps will always be executed.

## ContinueOnFailure

Some `[TestStep]` steps don't rely on the result of a previous test step. By adding the property `ContinueOnFailure` to a test step, test execution will continue with the next step even if the current step failed:

`[TestStep(ContinueOnFailure = true)]`

This cannot be applied to `[SetUp]` steps and `[TearDown]` steps (the latter are always executed).

# Test suite setup and teardown

It is also possible to define `[SetUp]` and `[TearDown]` steps for an entire test suite. These steps are always executed before any `[UseCase]` is executed and after every `[UseCase]` is executed.

To define such steps, create a class and equip it with the `[TestSuite]` attribute:

```
namespace MyTestSuite
{
  using JuiceCase.Framework.Attributes

  [TestSuite]
  public class TestSuiteClass
  {
    // Code goes here
  }
}
```

Every test suite can contain only one such class.

Within this class you can define `[SetUp]` and `[TearDown]` steps.

If any `[SetUp]` step of a Test Suite class fails, any further `[SetUp]` steps are skipped and none of the `[UseCase]`'s will be executed. However, all `[TearDown]` steps of the `[TestSuite]` class will be executed.