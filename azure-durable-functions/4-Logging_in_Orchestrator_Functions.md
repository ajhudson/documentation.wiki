# 4. Logging in Orchestrator Functions

- Use the 
- Log messages get written on every replay \(will make logs verbose and confusing to interpret\)
- However, there is a helper method to get around this
    - `log = ctx.CreateReplaySafeLogger(log);`
    - Will ensure messages don't get written to output more than they should

When the orchestrator function is running and it has already completed at least one task, then when the next activity is due to run, the function is invoked right from the top once again. In the `IDurableOrchestrationContext` interface there is a property called `IsReplaying` which is a `bool`. When it hits a part of the function it has been in before, it returns `true` but then when it hits a part of the function that it has never invoked before then the property is set to `false`.
