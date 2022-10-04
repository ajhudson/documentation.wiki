# 5a. Monitoring Workflows: Durable Functions API

When we trigger the start function for the durable function, we returned:

```
[FunctionName(nameof(ProcessVideoStarter))]

public static async Task<IActionResult> ProcessVideoStarter(

    [HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")]

    HttpRequest req,

    [DurableClient] IDurableOrchestrationClient starter,

    ILogger log)

{

    ... 
    string instanceId = await starter.StartNewAsync(nameof(OrchestratorFunctions.ProcessVideoOrchestrator), null, videoUrl);

    log.LogInformation("Started orchestration with ID = '{InstanceId}'", instanceId);

    return starter.CreateCheckStatusResponse(req, instanceId);

}
```

Note the `starter.CreateCheckStatusResponse` which returns some JSON:

```
{

   "id":"c29bd1c3929c41ec95b3ba1332262918",

   "statusQueryGetUri":"http://localhost:7071/runtime/webhooks/durabletask/instances/c29bd1c3929c41ec95b3ba1332262918?taskHub=TestHubName&connection=Storage&code=xcH1tiDBUTlzhKGaC6IhP4fuh8PmTsD_OSgg04DuW1eaAzFu5cX1XA==",

   "sendEventPostUri":"http://localhost:7071/runtime/webhooks/durabletask/instances/c29bd1c3929c41ec95b3ba1332262918/raiseEvent/{eventName}?taskHub=TestHubName&connection=Storage&code=xcH1tiDBUTlzhKGaC6IhP4fuh8PmTsD_OSgg04DuW1eaAzFu5cX1XA==",

   "terminatePostUri":"http://localhost:7071/runtime/webhooks/durabletask/instances/c29bd1c3929c41ec95b3ba1332262918/terminate?reason={text}&taskHub=TestHubName&connection=Storage&code=xcH1tiDBUTlzhKGaC6IhP4fuh8PmTsD_OSgg04DuW1eaAzFu5cX1XA==",

   "purgeHistoryDeleteUri":"http://localhost:7071/runtime/webhooks/durabletask/instances/c29bd1c3929c41ec95b3ba1332262918?taskHub=TestHubName&connection=Storage&code=xcH1tiDBUTlzhKGaC6IhP4fuh8PmTsD_OSgg04DuW1eaAzFu5cX1XA==",

   "restartPostUri":"http://localhost:7071/runtime/webhooks/durabletask/instances/c29bd1c3929c41ec95b3ba1332262918/restart?taskHub=TestHubName&connection=Storage&code=xcH1tiDBUTlzhKGaC6IhP4fuh8PmTsD_OSgg04DuW1eaAzFu5cX1XA=="

}
```

What do these properties mean? They all contain URL's which begin with: `http://localhost:7071/runtime/webhooks/durabletask/instances/{id}`. They also contain the `taskHub` `connection` and `code`\(secret API key, which can be recycled or revoked via the Azure portal\).  

|**Property**           |**Description**                                                                  |
|-----------------------|---------------------------------------------------------------------------------|
|`id`                   |Orchestration ID.                                                                |
|`statusQueryGetUri`    |Checks the status of workflow to see if it has completed and returns output data.|
|`sendEventPostUri`     |Allows us to send a message to a workflow.                                       |
|`terminatePostUri`     |Allows us to stop a workflow before it has completed                             |
|`purgeHistoryDeleteUri`|                                                                                 |
|`restartPostUri`       |                                                                                 |

Also note, that we can also add on a optional query string parameters: 

- `&showHistory=true`
- `&showHistoryOutput=true`

Here's an example of output from the `statusQueryGetUri`:

```
{

   "name":"ProcessVideoOrchestrator",

   "instanceId":"c29bd1c3929c41ec95b3ba1332262918",

   "runtimeStatus":"Completed",

   "input":"bum.mp4",

   "customStatus":null,

   "output":{

      "Transcoded":"bumtranscoded.mp4",

      "Thumbnail":"bumtranscodedthumbnail.png",

      "WithIntroLocation":"bumtranscodedthumbnailwithintro.mp4"

   },

   "createdTime":"2022-09-29T07:16:05Z",

   "lastUpdatedTime":"2022-09-29T07:16:21Z",

   "historyEvents":[

      {

         "EventType":"ExecutionStarted",

         "Correlation":null,

         "ScheduledStartTime":null,

         "Timestamp":"2022-09-29T07:16:05.9838609Z",

         "FunctionName":"ProcessVideoOrchestrator"

      },

      {

         "EventType":"TaskCompleted",

         "Result":"bumtranscoded.mp4",

         "Timestamp":"2022-09-29T07:16:11.2102546Z",

         "ScheduledTime":"2022-09-29T08:16:06.1598881+01:00",

         "FunctionName":"TranscodeVideo"

      },

      {

         "EventType":"TaskCompleted",

         "Result":"bumtranscodedthumbnail.png",

         "Timestamp":"2022-09-29T07:16:16.2858671Z",

         "ScheduledTime":"2022-09-29T08:16:11.2671453+01:00",

         "FunctionName":"ExtractThumbnail"

      },

      {

         "EventType":"TaskCompleted",

         "Result":"bumtranscodedthumbnailwithintro.mp4",

         "Timestamp":"2022-09-29T07:16:21.3305033Z",

         "ScheduledTime":"2022-09-29T08:16:16.3111582+01:00",

         "FunctionName":"PrependIntro"

      },

      {

         "EventType":"ExecutionCompleted",

         "OrchestrationStatus":"Completed",

         "Result":{

            "Transcoded":"bumtranscoded.mp4",

            "Thumbnail":"bumtranscodedthumbnail.png",

            "WithIntroLocation":"bumtranscodedthumbnailwithintro.mp4"

         },

         "Timestamp":"2022-09-29T07:16:21.3623148Z"

      }

   ]

}
```
