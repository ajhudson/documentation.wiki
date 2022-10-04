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
![image.png](image/image.png)

There are a lot of columns in `TestHubNameHistory`:
![image-1.png](image/image-1.png)

In `TestHubNameInstances` we can see status of a particular workflow:
![image-2.png](image/image-2.png)

And there are also entries under queues:
![image-3.png](image/image-3.png)
