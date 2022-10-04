# 3. Orchestrator Function Rules

Read more: [https://learn.microsoft.com/en\-us/azure/azure\-functions/durable/durable\-functions\-code\-constraints?tabs=csharp](https://learn.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-code-constraints?tabs=csharp)

- Must be deterministic
    - Always return the same result any time they're called with a specific set of input values and given the same state of the database.
    - The whole function will be replayed using "event sourcing". The process will start at the beginning of the function but each time it calls 
- DON'T
    - Use current date/time
    - Generate random numbers or GUIDs
    - Access data stores \(e.g. database, configuration\)
- DO
    - Use 
    - If you need generate a GUID / get data from database / pass configuration, then pass it into your orchestrator function with a POCO
    - Retrieve data in 
- Must be non\-blocking
    - No I/O to disk or network
    - No 
- No asynchronous operations should be initiated in the orchestrator functions
    - Except on 
    - No 
- Do not create infinite loops
    - Event history needs to be replay\-able
    - Some types of workflows which may need to be perpetually run will need a special method invoking called 
