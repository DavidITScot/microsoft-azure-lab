<h1>Configuring Resource Locks</h1>
<h2>Lab Overview</h2>
<h2>Lab Objectives</h2>

<h2>Task 1: Creating a resource group</h2>
Firstly, I will create a resource group using the group name as <code>IntroAzureRG</code> and select the <code>Central US</code> region.

<h2>Task 2: Creating a resource</h2>
I will then create a storage account with the name <code>resourcelock555</code> with basic information and wait for deployment to be completed

<h2>Task 3: Apply a read-only resource lock</h2>
On the resource on the side bar, I type in the search bar <code>Locks</code> and once on that page, I click <code>Add</code> and type out an appropriate Lock name <code>readonlylock</code>

<h2>Task 4: Add a container to the storage account</h2>
I will go back into the storage account and make sure to add a container from the sidebar to add my blobs 
However, this action cannot be preformed as the resource account is locked and will return an error

<h2>Task 5: Modify the resource lock and create a storage container</h2>
To overcome this, I went back into the <code>Locks</code> section and clicked on the lock I created and changed the lock type to delete.
I went back into the container section and attempted to create a container again and this time I was able to create the container.

<h2>Task 6: Deleting the storage account</h2>
I know want to delete the storage account to save on monthly costs, I will go to the overview section from the sidebar and click delete, however this cannot be deleted due to a delete lock 

<h2>Task 7: Remove the delete lock and delete the storage account</h2>
I went back onto the locks associated with the storage account and saw the lock previsouly created, I clicked delete to remove the lock 
I went to the overview for this storage acount and attempted another delete and sucessfully deleted the storage account
