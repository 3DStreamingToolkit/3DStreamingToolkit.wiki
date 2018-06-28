
This tutorial provides instructions on how to set up Azure Batch for use with the 3D Streaming Toolkit.
1. Log in to Azure.
2. Create a new Virtual Network.
3. Deploy a Signaling Server.
4. Create a new Azure Batch account.
5. Clone/Download the Batch Pool web app/api project.
6. Run the Web project, locally or in the cloud.
7. Invoke the Web API endpoint BatchApi with HTTP POST.
8.  Browse the Batch account using the Portal or Batch Explorer.
9. Customizing your Compute Nodes.
10. Setting up Azure AD for Batch usage.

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
 
# 8. Browse the Batch account using the Portal or Batch Explorer.

1. Revisit the Azure Portal at: https://portal.azure.com
2. Click on the Batch account you created earlier.
3. Browse the sections to see Applications, Pools and Jobs within that Batch account.

![08-batch-pool-contents](https://user-images.githubusercontent.com/779562/42059497-abc75cd4-7af1-11e8-81e8-b306e1db591e.png) 

# 9. Customizing your Compute Nodes.

When you call the [CreatePool() method](https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.batch.pooloperations.createpool?view=azure-dotnet) in the Batch SDK, you have several options how you want to create the Virtual Machines as Compute Nodes within your pool.

![09a-azure-batch-createpool-options](https://user-images.githubusercontent.com/779562/42060961-90c86a36-7af6-11e8-96ef-c5afd4e1df25.png)

* Option A: [Cloud Service Configuration](https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.batch.cloudserviceconfiguration?view=azure-dotnet): Windows Servers only
* Option B: [VM Configuration](https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.batch.virtualmachineconfiguration?view=azure-dotnet): Both Windows and Linux Servers, where Batch uses Scale Sets for Linux Servers.

**Option A**

When using a Cloud Service Configuration, you will have to pick a virtualMachineSize (e.g. standard_d1_v2) and an osFamily (e.g. 5 for Windows Server 2016). You may find the complete list of options here:
https://docs.microsoft.com/en-us/azure/cloud-services/cloud-services-sizes-specs

Sample Code:
```C#
pool = batchClient.PoolOperations.CreatePool(
    poolId: poolId,
    targetDedicatedComputeNodes: 3, // 3 compute nodes
    virtualMachineSize: "standard_d1_v2",  // single-core, 3.5 GB memory, 50 GB disk
    cloudServiceConfiguration: new CloudServiceConfiguration(osFamily: "5")); // Windows Server 2016
```
**Option B**

When using a Virtual Machine Configuration, you will get additional options to use an ImageReference, either from the Azure directory or from a custom image.

* If you use an ImageReference, you will have to provide values for the Publisher, Offer, SKU and NodeAgentSkuId. The quickest way to find out these values is in the Azure portal. Simply browse your Batch account in the Azure portal and click Add Pool to see what options are available to you.

```C#
var pool = batchClient.PoolOperations.CreatePool(
    poolId: poolId,
    targetDedicatedComputeNodes: 1,
    virtualMachineSize: "STANDARD_A1", 
    virtualMachineConfiguration: new VirtualMachineConfiguration(
        new ImageReference(
            offer: "UbuntuServer",
            publisher: "Canonical",
            sku: "14.04.5-LTS"),
        nodeAgentSkuId: "batch.node.ubuntu 14.04")
```

![09b-batch-pool-vm-options](https://user-images.githubusercontent.com/779562/42060992-ac10976e-7af6-11e8-852c-f288a78f97eb.PNG)

* If you choose to use a custom image, you will have to provide a path to the custom VM image. This VM image must be in 
the _same region and subscription as the Azure Batch account_. This makes your call to VirtualMachineConfiguration a lot simpler:

```C#

virtualMachineConfiguration: new VirtualMachineConfiguration(
    new ImageReference(virtualMachineImageId: VirtualMachineImageId),
    nodeAgentSkuId: "batch.node.windows amd64")

// where VirtualMachineImageId is in the following format 
// /subscriptions/xxxx-xxxxxx-xxxxx-xxxxxx/resourceGroups/myResourceGroup/providers/Microsoft.Compute/images/myImage
```

NOTE: When using a custom image, you may use Azure AD authentication to access the VM image. 

# 10. Setting up Azure AD for Batch usage.

To set up Azure AD for Batch usage, follow the instructions provided at:
* https://docs.microsoft.com/en-us/azure/batch/batch-aad-auth

This involves the following steps:
1. Register your application with a tenant
2. Get the tenant ID for your Active Directory
3. Use integrated authentication (not Service Principal)

When registering your Batch App, you will have to add it as either a Web App/API or a Native App. 
* If you choose the Web option, you will have to provide API Access Keys. 
* If you have a Console app (or other Native app), you should choose the Native option, which does not require any API Access Keys. 

When adding integrated authentication, you will have the option to select the Batch API by searching for one of the following:
a. MicrosoftAzureBatch (no spaces)
b. Microsoft Azure Batch (with spaces)
c. ddbf3205-c6bd-46ae-8127-60eb93363864 (the ID for the Batch API) 

As of this writing, Option B is the best way to add the Batch API, i.e. searching for Microsoft Azure Batch (with spaces). Registering your Batch application will allow you to use your custom VM image as described above.

After you've registered your Batch application, you may browse the Azure Portal under Azure Active Directory, then App Registrations to see a list of registered apps.

![10-azure-ad-batch](https://user-images.githubusercontent.com/779562/42062008-2307277c-7afa-11e8-8724-af02caae88a3.png)
 
# Related resources

* Azure Batch website: https://azure.microsoft.com/en-us/services/batch/
* Batch Documentation: https://docs.microsoft.com/en-us/azure/batch/
* Azure Batch in a Virtual Network: https://docs.microsoft.com/en-us/azure/batch/batch-virtual-network
* Batch Samples on GitHub: https://github.com/Azure/azure-batch-samples
* Azure Code Samples: https://azure.microsoft.com/en-us/resources/samples/?service=batch&sort=0
* Batch Pool Projects: https://github.com/shahedc/BatchPoolProjects
