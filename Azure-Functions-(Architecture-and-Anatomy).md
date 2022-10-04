## host.json

- Contains global configuration options like what version of runtime to use and application insight options. 
- Impacts all functions in a function app.

```
{
    "version": "2.0",
    "logging": {
        "applicationInsights": {
            "samplingSettings": {
                "isEnabled": true,
                "excludedTypes": "Request"
            }
        }
    }
}
```

## function.json

- Found in a directory within the 
- Contains configuration metadata for a particular function
- Can be edited in portal based functions
- C\# attributes are used to define triggers and bindings by "infrastructure as code"

```
[FunctionName(nameof(CreateToDo))]

public async Task<IActionResult> CreateToDo(

    [HttpTrigger(AuthorizationLevel.Anonymous, "post", Route = "todo")] HttpRequest req,

    [Table(Constants.ToDoName)] IAsyncCollector<TodoTableEntity> tableClient,

    [Queue(Constants.ToDoName)] IAsyncCollector<ToDoModel> toDoQueue,

    ILogger log)

{

    log.LogInformation("Adding an item to the ToDo list");

    string requestBody = await new StreamReader(req.Body).ReadToEndAsync();

    var input = JsonConvert.DeserializeObject<CreateToDoModel>(requestBody);

    var todo = new ToDoModel { ToDoId = Guid.NewGuid(), TaskDescription = input?.TaskDescription };

    var entity = this._mapper.Map<TodoTableEntity>(todo);

    

    await tableClient.AddAsync(entity);

    await toDoQueue.AddAsync(todo);

    return new CreatedAtRouteResult("GetAllTodos", todo);

}
```

is translated to:

```
{

  "generatedBy": "Microsoft.NET.Sdk.Functions.Generator-4.1.3",

  "configurationSource": "attributes",

  "bindings": [

    {

      "type": "httpTrigger",

      "route": "todo",

      "methods": [

        "post"

      ],

      "authLevel": "anonymous",

      "name": "req"

    },

    {

      "type": "table",

      "tableName": "ToDo",

      "name": "tableClient"

    },

    {

      "type": "queue",

      "queueName": "ToDo",

      "name": "toDoQueue"

    }

  ],

  "disabled": false,

  "scriptFile": "../bin/Randolph.ToDoFunctionApp.dll",

  "entryPoint": "Randolph.ToDoFunctionApp.ToDoApi.CreateToDo"

}
```

## local.settings.json

- Local configuration settings for the application
- Ignored by Git and Azure
- `IConfiguration`

```
{

    "IsEncrypted": false,

    "Values": {

        "AzureWebJobsStorage": "UseDevelopmentStorage=true",

        "FUNCTIONS_WORKER_RUNTIME": "dotnet"

    }

}
```

## Anatomy

![image](https://user-images.githubusercontent.com/15981649/193929064-5b0d5f23-7f40-43d4-81ba-1d4bf67ab4ea.png)
