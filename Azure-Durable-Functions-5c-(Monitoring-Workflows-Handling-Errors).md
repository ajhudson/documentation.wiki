# 5c. Monitoring Workflows: Handling Errors

## Exceptions in Activity Functions

We could use a `try...catch` and return a result back to the orchestrator to check if we should continue with the workflow.

```
[FunctionName(nameof(TranscodeVideo))] 
public static async Task<string> TranscodeVideo([ActivityTrigger] string inputVideo, ILogger log) 
{ 
    const string FileSuffix = "transcoded.mp4"; 
     
    log.LogInformation("Transcoding {InputVideo}", inputVideo); 
     
    // simulate doing the activity (replace with FFMPEG) 
    try 
    { 
        var output = PerformTranscode(inputVideo); 
        return new { Success = true, Output = output }; 
    } 
    catch (Exception e) 
    { 
        return new { Success = false, Error = e.Message }; 
    }  
}
```

Or we don't have to do this, we could actually put the `try...catch` in the orchestrator function itself:

```
[FunctionName(nameof(ProcessVideoOrchestrator))] 
public static async Task<ProcessVideoResult> ProcessVideoOrchestrator([OrchestrationTrigger] IDurableOrchestrationContext context) 
{ 
    try 
    { 
        var transcodedLocation = await context.CallSubOrchestratorAsync<string>(nameof(ActivityFunctions.TranscodeVideo), videoLocation); 
        var thumbnailLocation = await context.CallSubOrchestratorAsync<string>(nameof(ActivityFunctions.ExtractThumbnail), transcodedLocation); 
        var withIntroLocation = await context.CallSubOrchestratorAsync<string>(nameof(ActivityFunctions.PrependIntro), thumbnailLocation);

        return new { Success = true, Output = withIntroLocation }; 
    } 
    catch (Exception e) 
    { 
        await context.CallSubOrchestratorAsync<string>("Some_CleanUp"); 
         
        return new { Success = false, Error = e.Message }; 
    }
}
```

Exceptions in the orchestration function should be less likely as it has to be deterministic and not have any I/O operations.

**Note:** `CallSubOrchestratorAsync` is a method to be used to call another orchestration function. This means you can split orchestration function up.

If an error occurs in an activity function then the starter function will still succeed. However, if we check the `statusQueryGetUri` then we will see:

```
{

   "name":"ProcessVideoOrchestrator",

   "instanceId":"4a9c484a13644925a58e0553081cacba",

   "runtimeStatus":"Failed",

   "input":"error.mp4",

   "customStatus":null,

   "output":"Orchestrator function 'ProcessVideoOrchestrator' failed: The activity function 'ExtractThumbnail' failed: \"failed to extract thumbnail\". See the function execution logs for additional details.",

   "createdTime":"2022-09-29T20:41:32Z",

   "lastUpdatedTime":"2022-09-29T20:41:37Z"

}
```

We can see the error message in the log too:
![image](https://user-images.githubusercontent.com/15981649/193928893-c7e7cb24-70f2-425f-98c2-4c5b6e7c913f.png)
