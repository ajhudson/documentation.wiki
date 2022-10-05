Microsoft usually recommend that solutions [have at least 80% code coverage](https://learn.microsoft.com/en-us/visualstudio/test/using-code-coverage-to-determine-how-much-code-is-being-tested?view=vs-2022&tabs=csharp#analyze-code-coverage).

However, not everything is testable. Typically in a [clean code / onion architecture](https://github.com/jasontaylordev/CleanArchitecture) this would be for anything that accesses an external resource such as a database repository, or a HTTP client accessing an API. These would be mocked in order to test business logic.

It is handy to exclude things such as repos