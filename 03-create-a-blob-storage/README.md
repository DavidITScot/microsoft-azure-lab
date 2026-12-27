<h1>Creating a Blob Storage</h1>
<h2>📌 Lab Overview</h2>

<p>
This lab explores Azure Blob Storage, focusing on creating and configuring a storage account and managing blob containers. It introduces Azure's object storage capabilities and demonstrates how unstructured data can be stored and organised in the cloud.
</p>

<h2>🎯 Lab Objectives</h2>

<ul>
  <li>Create and configure an Azure Storage Account.</li>
  <li>Understand the purpose of Azure Blob Storage.</li>
  <li>Create and manage blob containers.</li>
  <li>Upload and store files within a blob container.</li>
  <li>Explore how Azure stores and organises unstructured data.</li>
</ul>

<h2>Task 1: Create a storage account</h2>
I navigated to the search bar and typed <code>Storage Center| Blob Storage</code> and selected create.
I filled in the correct details making sure to create a new resource group <code>IntroAzureRG</code>
After the deployment was created I made sure that my blob storage account was live <code>myblob154</code>.
##pic 31

<h2>Task 2: Work with blob storage</h2>
On the storage account, I went to <code>Data storage</code> on the side bar and from the drop down menu clicked <code>Containers</code>
I clicked on <code>Add container</code> and named my new container and the anonynous access level.
I selected the <code>Upload</code> button and uploaded a picture from my computer.
I then copied the <code>url</code> and pasted it into my browser and was met with an error.

<h2>Task 3: Change the access level of my blob</h2>
I went back to the container section and ticked my container <code>myblob</code> and clicked the <code>Change access level</code> and changed it to <code>Blob (anonymous read access for blobs only)</code>.
I refreshed the page from task 2 and my image showed up.
