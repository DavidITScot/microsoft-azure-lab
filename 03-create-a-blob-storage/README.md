<p align="center">
  <a href="../">
    🏠 Main Repository
  </a>
  &nbsp; | &nbsp;
  <a href="../02-managing-users-in-azure/">
    ⬅️ Previous Chapter
  </a>
  &nbsp; | &nbsp;
  <a href="../04-estimate-workload-costs-by-using-the-pricing-calculator/">
    Next Chapter ➡️
  </a>
</p>

<hr>

<h1 align="center">Lab 3: Creating and Configuring Azure Blob Storage</h1>

<h2>📌 Lab Overview</h2>

<p>
This lab explores Azure Blob Storage, focusing on creating and configuring a storage account, managing blob containers and uploading files. It demonstrates how Azure provides scalable object storage for unstructured data and how access levels control the availability of stored content.
</p>

<h2>🎯 Lab Objectives</h2>

<ul>
  <li>Create and configure an Azure Storage Account.</li>
  <li>Understand the purpose and functionality of Azure Blob Storage.</li>
  <li>Create and manage blob containers.</li>
  <li>Upload and store files within a blob container.</li>
  <li>Configure anonymous access levels for blob storage.</li>
  <li>Understand how access permissions affect the availability of stored data.</li>
</ul>

<hr>

<h2>🛠️ Task 1: Creating a Storage Account</h2>

<p>
Navigated to the Azure portal and searched for <code>Storage Accounts</code>, selecting <strong>Create</strong> to begin configuring a new storage account.
</p>

<p>
Configured the required settings, including selecting the existing resource group <code>IntroAzureRG</code> and specifying the storage account name <code>myblob154</code>.
</p>

<p>
After reviewing the configuration, I initiated the deployment and verified that the storage account had been successfully created and was operational.
</p>

<p align="center">   <img src="images/31-creating-storage-account.png" width="800" alt="Creating an Azure Storage Account"> </p>

<hr>

<h2>📂 Task 2: Creating a Blob Container and Uploading a File</h2>

<p> Opened the newly created storage account and navigated to <strong>Data Storage → Containers</strong> using the navigation menu. </p>

<p> Selected <strong>+ Container</strong> to create a new blob container, configured its name as <code>myblob</code> and initially selected a private access level. </p>

<p> Once the container was created, I used the <strong>Upload</strong> option to upload an image from my local computer into the container. </p>

<p>
After uploading the image, I copied its blob URL and attempted to access it through a web browser. The request returned an error because the container was configured with private access, preventing anonymous users from viewing the file.
</p>

<p align="center">
  <img src="images/32-url-error.png" width="800" alt="Attempting to access a privately stored blob">
</p>

<hr>

<h2>🔐 Task 3: Configuring Anonymous Blob Access</h2>

<p> Returned to the Containers section, selected the <code>myblob</code> container and opened the <strong>Change access level</strong> settings. </p>

<p> Changed the access level to <code>Blob (anonymous read access for blobs only)</code>. This allows users with the blob URL to read individual blobs without requiring authentication, while preventing anonymous access to the container listing. </p>

<p> After saving the changes, I refreshed the browser page containing the previously copied blob URL. The image successfully displayed, confirming that anonymous read access had been configured correctly. </p>

<p align="center">
  <img src="images/33-change-access.png" width="800" alt="Configuring anonymous blob access">
</p>

<p align="center">
  <img src="images/34-image-show.png" width="800" alt="Successfully accessing the uploaded image">
</p>

<hr>

<h2>📚 Skills Demonstrated</h2>

<ul>
  <li>Azure Storage Account creation and configuration.</li>
  <li>Azure Blob Storage and container management.</li>
  <li>Uploading and managing unstructured data.</li>
  <li>Configuring anonymous access permissions.</li>
  <li>Understanding public and private storage access.</li>
  <li>Troubleshooting storage access and permission issues.</li>
</ul>
<hr>

<h3 align="center">📖 Chapter Navigation</h3>

<p align="center">
  <a href="../02-managing-users-in-azure/">
    ⬅️ Previous Chapter
  </a>
  &nbsp; | &nbsp;
  <a href="../04-estimate-workload-costs-by-using-the-pricing-calculator/">
    Next Chapter ➡️
  </a>
</p>

<p align="center">
  <a href="../">
    🏠 Return to Main Repository
  </a>
</p>

