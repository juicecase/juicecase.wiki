The sandbox is a location on the executing computer (or a network share) which you can use in your test execution to store temporary files. This is especially useful in conjunction with the [`TestDataRepository`](https://github.com/juicecase/juicecase/wiki/Test-Data-Repository) so you can copy test data to the sandbox location to perform tests on them without altering the original test data.

To utilize the sandbox, simply add a field or property for the interface `ISandbox` in your `[UseCase]`:

```
namespace MyTestSuite
{
    using JuiceCase.Framework.Attributes;
    using JuiceCase.Framework.TestEnvironment;

    [UseCase]
    public class My_UseCase
    {
        private ISandbox Sandbox;

        // Code goes here
    }
}
```

JuiceCase will make sure that your use case instance will be provided with an instance of a sandbox object.

# Important methods of the sandbox

## CopyFile(string source, string copyAs = null)

Copies the file or directory from `source` to the sandbox location.

## CleanUp()

Deletes all files and directories in the sandbox location.

## CleanUp(string... path)

Deletes the file or directory `path` within the sandbox location.