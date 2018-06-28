
This tutorial provides instructions on how to set up Azure Batch for use with the 3D Streaming Toolkit.
1. Log in to Azure.
2. Create a new Virtual Network.
3. Deploy a Signaling Server.
4. Create a new Azure Batch account.
5. Clone/Download the Batch Pool web app/api project.
6. Run the Web project, locally or in the cloud.
7. Invoke the Web API endpoint BatchApi with HTTP POST.
8.  Browse the Batch account using the Portal or Batch Explorer.

# 1. Log in to Azure.

Log in to the Azure Portal at: https://portal.azure.com

![01-login-portal](https://user-images.githubusercontent.com/779562/42053151-c261c35c-7ade-11e8-953a-6560c88a54c2.png)

 
# 2. Create a new Virtual Network.

1. Click + "Create a resource".
2. Search for Virtual Network and click to proceed.
3. Complete the fields for the network's Name, Address Space, Subscription, Resource Group, Location, Subnet, Address Range, DDoS Protection Level, and any Service Endpoints. 
4. For more information, refer to the following guide: https://docs.microsoft.com/en-us/azure/virtual-network/quick-create-portal

![02-virtual-network-create](https://user-images.githubusercontent.com/779562/42053400-667801c2-7adf-11e8-8bc5-ab938cddb955.png)
 
# 3. Deploy a Signaling Server.

1. Refer to the Signaling Server from the following repo: https://github.com/anastasiia-zolochevska/signaling-server
2. Clone the repo locally if you wish to download the code.
3. Click the "Deploy to Azure" button directly from the repo's Readme page.

![03-signaling-server-deploy](https://user-images.githubusercontent.com/779562/42054080-676a9d9a-7ae1-11e8-9d25-9893d261bebc.PNG)
 
# 4. Create a new Azure Batch account.

1. Click + "Create a resource".
2. Search for Batch Service and click to proceed.
3. Complete the fields for the Batch Account's Name, Subscription, Resource Group (use existing), Location, Storage Account, Pool Allocation Mode (Batch Service or User Subscription). 
4. For more information, refer to the upper sections of the following guide: https://docs.microsoft.com/en-us/azure/batch/quick-create-portal
5. NOTE: you won't have to create any pools or nodes manually because we will do this programmatically using the Batch SDK.

![04-batch-create](https://user-images.githubusercontent.com/779562/42054261-e0fadb2a-7ae1-11e8-8e76-e19c36a7dd0d.PNG)
 
# 5. Clone/Download the Batch Pool web app/api project.

1. Refer to the Batch Pool Web App project from the following repo (TODO: subject to change after merging branch with master): https://github.com/3DStreamingToolkit/cloud-deploy/tree/function-batch/function-batch/BatchPoolWebApp
2. Clone the repo locally and open it in Visual Studio 2017.
3. Build the solution in Visual Studio 2017.

![05-batch-pool-web-app](https://user-images.githubusercontent.com/779562/42054585-d39d8b16-7ae2-11e8-8cb6-a97c34172fb2.PNG)
 
# 6. Run the Web project, locally or in the cloud.

1. Update the JSON configuration file for your environment.
2. During development, use the file "appsettings.Development.json"
3. Refer to the sample settings below and replace with your own values:
4. Run the Web App project locally or after deploying to your Azure account.

```json
{
  "BatchAccountName": "REPLACE_BATCH_ACCOUNT_NAME",
  "BatchAccountKey": "REPLACE_BATCH_ACCOUNT_KEY",
  "BatchAccountUrl": "REPLACE_BATCH_ACCOUNT_URL",
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "System": "Information",
      "Microsoft": "Information"
    }
  }
}
```
 
# 7. Invoke the Web API endpoint BatchApi with HTTP POST.

1. Make a note of the Web API endpoint and append the API controller name, e.g. https://localhost:44329/api/BatchApi
2. Prepare to call the endpoint with a POST request, e.g. using a tool such as Postman
3. Use the JSON sample below and replace the values to provide your own input.
4. Call the endpoint and observe the response.

```json
{
  "signalingServer": "SIGNALING_URI", // Required
  "signalingServerPort": 80, // Required
  "renderingPoolId": "RENDERING_POOL_ID",
  "renderingJobId": "RENDERING_JOB_ID",
  "dedicatedRenderingNodes": 1,
  "maxUsersPerRenderingNode": 1,
  "turnPoolId": "TURN_POOL_ID",
  "dedicatedTurnNodes": 1
}
```

![07-web-api-post](https://user-images.githubusercontent.com/779562/42055254-941b6f2e-7ae4-11e8-8f19-c20687143d0f.PNG)
 
# 8 Browse the Batch account using the Portal or Batch Explorer.

1. Revisit the Azure Portal at: https://portal.azure.com
2. Click on the Batch account you created earlier.
3. Browse the sections to see Applications, Pools and Jobs within that Batch account.

![08-batch-pool-contents](https://user-images.githubusercontent.com/779562/42059497-abc75cd4-7af1-11e8-81e8-b306e1db591e.png) 
 
# Related resources

* Azure Batch website: https://azure.microsoft.com/en-us/services/batch/
* Batch Documentation: https://docs.microsoft.com/en-us/azure/batch/
* Azure Batch in a Virtual Network: https://docs.microsoft.com/en-us/azure/batch/batch-virtual-network
* Batch Samples on GitHub: https://github.com/Azure/azure-batch-samples
* Azure Code Samples: https://azure.microsoft.com/en-us/resources/samples/?service=batch&sort=0
* Batch Pool Projects: https://github.com/shahedc/BatchPoolProjects
