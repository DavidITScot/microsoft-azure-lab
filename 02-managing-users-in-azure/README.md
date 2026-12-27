<h1>Managing Users in Azure</h1>
<h2>Lab Overview</h2>
<h2>Lab Objectives</h2>

<h2>Task 1: Create resource group</h2>
I will create a new resoruce group called <code>ITUser</code>

<h2>Task 2: Create a virtual network</h2>
I created a virtual network making sure it was going into the same resoruce group and wait for deplopyment

<h2>Task 3: Create a security group</h2>
i will then create a securtiy group called <code>readers</code>

<h2>Task 4: Adding users</h2>
I will then go back to the main page of Micrsoft Entra ID and on the side bar go to <code>manage</code> and then <code>users</code>
I will then click create new user and fill in the correct details that would be given to me so the users details are right

<h2>Task 5: Adding user to security group</h2>
I will then click Alex and then edit and look for <code>Add to group</code> and add Alex to <code>readers</code>

<h2>Task 6: Assign reader role/scope to secuity group</h2>
I went back to the resource group and went into Access control (IAM)
I will then click on roles on the IAM page and look for reader and then view details then Assignments and then click ass assigment
i will then click reader and then next 
the next page  i will select memebers and select the group <code>readers</code>
I went to the virtual network to see if the role has been inherited, it has

Task 7: Testing 
i went back to microsft entra and clicked on authenication methods and clicked a tempory access path, i clikced on selct group and added the <code>readers</code>
I went back to alex and on the side bar clicked <code>authentication methodsM</code> and then <code>Add authentication method</code> and clcked tempory access pass
I used this to access Alex account to see if the permissions were working.

