<p align="center">
  <a href="../">
    🏠 Main Repository
  </a>
  &nbsp; | &nbsp;
  <a href="../02-managing-users-in-azure/">
    Next Chapter ➡️
  </a>
</p>

<hr>

<h1 align="center">Lab 1: Creating a Resource Group & Adding a Resource</h1>

<h2>📌 Lab Overview</h2>

This lab explores the fundamentals of Azure Resource Management, focusing on creating a resource group and deploying a virtual machine within it. It demonstrates how Azure resources are organised and managed through the Azure portal.

<h2>🎯 Lab Objectives</h2>
<ul>
<li>Create an Azure Resource Group.</li>
<li>Configure and deploy an Azure Resource</li>
<li>Understand how Azure resources are organised within resource groups.</li>
<li>Verify successful resource deployment.</li>
</ul>

<h2>🛠️ Task 1: Creating a Resource Group</h2>

Created a new resource group through the Azure portal by navigating to Resource Groups and selecting Create.
Configured the following settings:
Subscription: Selected Azure subscription.
Resource Group Name: <code>IntroAzureRG</code>
Region: <code>Central US</code>.
Reviewed the configuration and completed the deployment.

<p align="center">
  <img src="images/01-create-resource-group.png" width="800" alt="Creating an Azure Resource Group">
</p>

<h2>💻 Task 2: Deploying a Virtual Machine</h2>

Navigated to the newly created resource group and selected Create to begin deploying a new Azure Virtual Machine.
Configured the virtual machine by specifying its name, region, operating system image, size and authentication credentials.
After reviewing the configuration, the deployment was initiated through the Azure portal.

<p align="center">   <img src="images/03-create-virtual-machine.png" width="800" alt="Configuring an Azure Virtual Machine"> </p>

<p align="center">   <img src="images/04-deployment-complete.png" width="800" alt="Successful Virtual Machine Deployment"> </p>

<h2>🔍 Task 3: Verifying Resource Deployment</h2>

Once deployment was complete, navigated back to the IntroAzureRG resource group to verify that the virtual machine had been successfully provisioned.
The Overview page confirmed that the virtual machine was listed within the resource group, alongside its associated Azure resources, including the network interface and managed disk.

<p align="center">
  <img src="images/05-verify-virtual-machine.png" width="800" alt="Verifying the Virtual Machine within the Resource Group">
</p>

<h2>📚 Skills Demonstrated</h2>
<ul>
<li>Azure Resource Group creation and management.</li>
<li>Azure portal navigation and resource configuration.</li>
<li>Virtual Machine provisioning and deployment.</li>
<li>Resource organisation and deployment verification.</li>
<li>Understanding Azure resource dependencies.</li>
</ul>
<hr>

<h3 align="center">📖 Chapter Navigation</h3>

<p align="center">
  <a href="../02-managing-users-in-azure/">
    Next Chapter: Managing Users ➡️
  </a>
</p>

<p align="center">
  <a href="../">
    🏠 Return to Main Repository
  </a>
</p>
