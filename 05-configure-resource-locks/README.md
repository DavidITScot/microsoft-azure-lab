<p align="center">
  <a href="../">
    🏠 Main Repository
  </a>
  &nbsp; | &nbsp;
  <a href="../04-estimate-workload-costs-by-using-the-pricing-calculator/">
    ⬅️ Previous Chapter
  </a>
</p>

<hr>

<h1 align="center">Lab 5: Configuring Azure Resource Locks</h1>

<h2>📌 Lab Overview</h2>

<p>
This lab explores Azure Resource Locks and their role in protecting cloud resources from accidental deletion or modification. It demonstrates how management locks can be applied to Azure resources, the differences between Read-only and Delete locks, and how these restrictions affect resource management operations.
</p>

<h2>🎯 Lab Objectives</h2>

<ul>
  <li>Understand the purpose of Azure Resource Locks.</li>
  <li>Create and configure Azure resources within a resource group.</li>
  <li>Apply Read-only and Delete locks to Azure resources.</li>
  <li>Understand how resource locks restrict management operations.</li>
  <li>Modify and remove resource locks when required.</li>
  <li>Understand how resource locks help prevent accidental changes and deletion.</li>
</ul>

<hr>

<h2>🛠️ Task 1: Creating a Resource Group</h2>

<p>
Created a new resource group through the Azure portal, using the name <code>IntroAzureRG</code> and selecting <code>Central US</code> as the deployment region.
</p>

<p> The resource group would provide a container for organising and managing the Azure resources used throughout this lab. </p>

<p align="center">   <img src="images/5-1-resource-group.png" width="800" alt="Creating an Azure Resource Group"> </p>

<hr>

<h2>💾 Task 2: Creating a Storage Account</h2>

<p>
Within the newly created resource group, I configured and deployed an Azure Storage Account named <code>resourcelock555</code>.
</p>

<p>
After entering the required configuration details, I reviewed the settings and initiated the deployment. Once completed, I verified that the storage account had been successfully provisioned.
</p>

<p align="center">
  <img src="images/5-2-resource.png" width="800" alt="Creating an Azure Storage Account">
</p>

<hr>

<h2>🔒 Task 3: Applying a Read-only Resource Lock</h2>

<p>
Navigated to the storage account and selected <strong>Locks</strong> from the resource management options in the sidebar.
</p>

<p>
Selected <strong>+ Add</strong> to create a new resource lock, configured its name as <code>readonlylock</code> and selected the <code>Read-only</code> lock type.
</p>

<p> This lock restricts modification and deletion operations on the protected resource, helping prevent accidental changes to its configuration. </p>

<p align="center">   <img src="images/5-3-read-only-lock.png" width="800" alt="Applying a Read-only Resource Lock"> </p>

<hr>

<h2>🚫 Task 4: Attempting to Create a Storage Container</h2>

<p>
Returned to the storage account and navigated to the <strong>Containers</strong> section to create a new blob container.
</p>

<p>
However, the operation was unsuccessful because the Read-only lock prevented the creation of the container. This demonstrated how resource locks can restrict management operations, even when the user has the necessary permissions.
</p>

<p align="center">
  <img src="images/5-4-container-locked.png" width="800" alt="Storage Container Creation Blocked by Read-only Lock">
</p>

<hr>

<h2>🔄 Task 5: Modifying the Resource Lock</h2>

<p>
Returned to the <strong>Locks</strong> section and modified the existing resource lock, changing its type from <code>Read-only</code> to <code>Delete</code>.
</p>

<p> A Delete lock prevents the resource from being deleted while still allowing permitted modifications. This means normal management operations, such as creating a storage container, can proceed. </p>

<p> After changing the lock type, I returned to the Containers section and successfully created a new storage container. </p>

<p align="center">   <img src="images/5-5-lock-deleted.png" width="800" alt="Modifying the Resource Lock"> </p>

<p align="center">
  <img src="images/5-6-container-created.png" width="800" alt="Successfully Creating a Storage Container">
</p>

<hr>

<h2>🗑️ Task 6: Attempting to Delete the Storage Account</h2>

<p> Navigated to the storage account Overview page and attempted to delete the resource. </p>

<p>
The deletion was unsuccessful because the Delete lock was still applied. This demonstrated how Azure Resource Locks can protect important resources from accidental deletion, even when a user has the required permissions to manage them.
</p>

<hr>

<h2>🔓 Task 7: Removing the Delete Lock and Deleting the Storage Account</h2>

<p>
Returned to the <strong>Locks</strong> section of the storage account and located the previously configured Delete lock.
</p>

<p> Removed the lock to allow the storage account to be deleted. I then returned to the Overview page and repeated the deletion process, which completed successfully. </p>

<p> Finally, I verified the removal of the resources used throughout the lab. </p>

<p align="center">   <img src="images/5-7-delete-lock.png" width="800" alt="Removing the Delete Resource Lock"> </p>

<p align="center">
  <img src="images/5-8-rg-deleted.png" width="800" alt="Verifying Resource Deletion">
</p>

<hr>

<h2>📚 Skills Demonstrated</h2>

<ul>
  <li>Azure Resource Lock configuration and management.</li>
  <li>Understanding Read-only and Delete lock types.</li>
  <li>Applying resource protection mechanisms.</li>
  <li>Managing Azure Storage Accounts and resources.</li>
  <li>Troubleshooting operations restricted by resource locks.</li>
  <li>Understanding resource protection and accidental deletion prevention.</li>
</ul>

<hr>

<h3 align="center">📖 Chapter Navigation</h3>

<p align="center">
  <a href="../04-estimate-workload-costs-by-using-the-pricing-calculator/">
    ⬅️ Previous Chapter
  </a>
</p>

<p align="center">
  <a href="../">
    🏠 Return to Main Repository
  </a>
</p>
