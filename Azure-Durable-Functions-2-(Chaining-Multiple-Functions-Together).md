# 2. Chaining Multiple Functions Together

Orchestrator function allows us to see the overall picture of a workflow without having to look at lots of separate functions.

Firstly, you have a Starter function which triggers the start of the workflow. The trigger could a HTTP request:

```
[FunctionName(nameof(ProcessVideoStarter))]

public static async Task<IActionResult> ProcessVideoStarter(

    [HttpTrigger(AuthorizationLevel.Anonymous, "get", "post")]

    HttpRequest req,

    [DurableClient] IDurableOrchestrationClient starter,

    ILogger log)

{

    const string videoKey = "video";

    var queryStringParams = req.GetQueryParameterDictionary();

    if (!queryStringParams.ContainsKey(videoKey))

    {

        return new BadRequestObjectResult($"Expected a query string parameter: {videoKey}");

    }

    string videoUrl = queryStringParams[videoKey];

    // Function input comes from the request content.

    string instanceId = await starter.StartNewAsync(nameof(OrchestratorFunctions.ProcessVideoOrchestrator), null, videoUrl);

    log.LogInformation("Started orchestration with ID = '{InstanceId}'", instanceId);

    return starter.CreateCheckStatusResponse(req, instanceId);

}
```

Then you have the orchestrator function:

```
[FunctionName(nameof(ProcessVideoOrchestrator))]

public static async Task<ProcessVideoResult> ProcessVideoOrchestrator([OrchestrationTrigger] IDurableOrchestrationContext context, ILogger log)

{

    var safeLogger = context.CreateReplaySafeLogger(log);

    // We can get the input of any serializable type

    var videoLocation = context.GetInput<string>();

    safeLogger.LogInformation("Got the {VideoLocation}", videoLocation);

    // Pass onto the next function (this could be long-running). The function will sleep once a message has been queued to pass this part of the workflow on.

    // This also means no charge is incurred as the function is not being used

    void LogAboutToInvoke(string functionName) => safeLogger.LogInformation("About to invoke {FunctionName}", functionName);

    LogAboutToInvoke(nameof(ActivityFunctions.TranscodeVideo));

    var transcodedLocation = await context.CallActivityAsync<string>(nameof(ActivityFunctions.TranscodeVideo), videoLocation);

    LogAboutToInvoke(nameof(ActivityFunctions.ExtractThumbnail));

    var thumbnailLocation = await context.CallActivityAsync<string>(nameof(ActivityFunctions.ExtractThumbnail), transcodedLocation);

    LogAboutToInvoke(nameof(ActivityFunctions.PrependIntro));

    var withIntroLocation = await context.CallActivityAsync<string>(nameof(ActivityFunctions.PrependIntro), thumbnailLocation);

    return new ProcessVideoResult(transcodedLocation, thumbnailLocation, withIntroLocation);

}
```

and this coordinates all the activity functions to make sure they are invoked in the correct order and in a timely manner.

```
[FunctionName(nameof(TranscodeVideo))]

public static async Task<string> TranscodeVideo([ActivityTrigger] string inputVideo, ILogger log)

{

    const string fileSuffix = "transcoded.mp4";

    

    log.LogInformation("Transcoding {InputVideo}", inputVideo);

    

    // simulate doing the activity (replace with FFMPEG)

    await Task.Delay(5000);

    return $"{Path.GetFileNameWithoutExtension(inputVideo)}{fileSuffix}";

}
```

```
[FunctionName(nameof(ExtractThumbnail))]

public static async Task<string> ExtractThumbnail([ActivityTrigger] string inputVideo, ILogger log)

{

    const string fileSuffix = "thumbnail.png";

    

    log.LogInformation("Extracting thumbnail for {InputVideo}", inputVideo);

    

    // simulate doing the activity (replace with FFMPEG)

    await Task.Delay(5000);

    return $"{Path.GetFileNameWithoutExtension(inputVideo)}{fileSuffix}";

}
```

```
[FunctionName(nameof(PrependIntro))]

public static async Task<string> PrependIntro([ActivityTrigger] string inputVideo, ILogger log)

{

    const string fileSuffix = "withintro.mp4";

    

    // We are getting the intro location from environment variables rather than passing it in because it otherwise would have violated the orchestration function constraints

    // Alternatively we could have got this value before we called the orchestrator and passed it into the orchestrator itself which in turn would be passed to the activity function

    var introLocation = Environment.GetEnvironmentVariable("IntroLocation");

    log.LogInformation("Prepending Intro {IntroLocation} to {InputVideo}", introLocation, inputVideo);

    

    // simulate doing the activity (replace with FFMPEG)

    await Task.Delay(5000);

    

    return $"{Path.GetFileNameWithoutExtension(inputVideo)}{fileSuffix}";

}
```
