# Introduction

"Azure Batch is a platform service for running large-scale parallel and high-performance computing (HPC) applications efficiently in the cloud. Azure Batch schedules compute-intensive work to run on a managed collection of virtual machines, and can automatically scale compute resources to meet the needs of your jobs."

"With Azure Batch, you can easily define Azure compute resources to execute your applications in parallel, and at scale. There's no need to manually create, configure, and manage an HPC cluster, individual virtual machines, virtual networks, or a complex job and task scheduling infrastructure. Azure Batch automates or simplifies these tasks for you."

More info on Azure Batch .NET Client Library: [https://docs.microsoft.com/en-us/dotnet/api/overview/azure/batch?view=azure-dotnet](https://docs.microsoft.com/en-us/dotnet/api/overview/azure/batch?view=azure-dotnet)

# VMs in 3D Streaming Toolkit

The 3D Streaming Toolkit requires at least 1 Linux virtual machine to act as a [TURN](https://en.wikipedia.org/wiki/Traversal_Using_Relays_around_NAT) server and a pool of Windows Server virtual machines to run the rendering engine on NVIDIA GPUs. Azure Batch allows us to spin up these VMs in their own pools, within a designated virtual network (vnet).

Please note that "The virtual network must be in the same region and subscription as the Azure Batch account. The specified subnet should have enough free IP addresses to accommodate the number of nodes in the pool. If the subnet doesn't have enough free IP addresses, the pool will partially allocate compute nodes, and a resize error will occur. "

More info on setting NetworkConfiguration.SubnetId: [https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.batch.networkconfiguration.subnetid?view=azure-dotnet#Microsoft_Azure_Batch_NetworkConfiguration_SubnetId](https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.batch.networkconfiguration.subnetid?view=azure-dotnet#Microsoft_Azure_Batch_NetworkConfiguration_SubnetId)

# API Endpoint for Batch Orchestration

To make it easier to spin up the necessary VMs for a 3DST server environment, a Web API endpoint has been provided. The endpoint can be used to submit an HTTP POST request with the necessary required (and some optional) parameters. A Web API project named "BatchPoolWebApp" is available in the following GitHub repository:
[https://github.com/3DStreamingToolkit/cloud-deploy](https://github.com/3DStreamingToolkit/cloud-deploy)

The Web API project uses [ASP.NET Core 2.1](https://docs.microsoft.com/en-us/aspnet/core/?view=aspnetcore-2.1) and it requires [Visual Studio 2017](https://visualstudio.com/vs) (v15.7 or higher) and the [.NET Core SDK](https://www.microsoft.com/net/learn/apps/web/get-started/).

Below is a sample snippet of the JSON input that can be provided:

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


# Resources & Links:
* Azure Batch website: https://azure.microsoft.com/en-us/services/batch/
* Batch Documentation: https://docs.microsoft.com/en-us/azure/batch/
* Batch Samples on GitHub: https://github.com/Azure/azure-batch-samples
* Azure Code Samples: https://azure.microsoft.com/en-us/resources/samples/?service=batch&sort=0
* Batch Pool Projects: https://github.com/shahedc/BatchPoolProjects

