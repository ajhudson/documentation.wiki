# 5b. Monitoring Workflows: Task Hubs

## Looking inside Task Hubs

- Durable Functions store state in Azure Storage
- Azure Storage Explorer can be used to inspect
    - [https://azure.microsoft.com/en\-us/products/storage/storage\-explorer/](https://azure.microsoft.com/en-us/products/storage/storage-explorer/)
    - Explore contents of online storage accounts
    - Explore local storage emulator contents
- Default Task Hub name
    - Same as function app name when running in Azure
    - "TestHubName" when running outside Azure
    - Can be configured in 

Here is where the logs are for in the storage emulator

![image](https://user-images.githubusercontent.com/15981649/193928657-d591b278-2604-4b26-83d1-4ab08d390b8a.png)

There are a lot of columns in `TestHubNameHistory`:

![image](https://user-images.githubusercontent.com/15981649/193928684-997e053a-828b-4d5b-be37-8a3a8a16d44c.png)

In `TestHubNameInstances` we can see status of a particular workflow:

![image](https://user-images.githubusercontent.com/15981649/193928726-ec3144f4-11d3-4244-b1b9-c7d479eba9ae.png)

And there are also entries under queues:

![image](https://user-images.githubusercontent.com/15981649/193928741-fcc2dc36-f008-40e2-9118-3edebd85f110.png)
