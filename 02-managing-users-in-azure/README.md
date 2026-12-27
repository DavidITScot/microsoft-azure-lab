<p align="center">
  <a href="../">
    🏠 Main Repository
  </a>
  &nbsp; | &nbsp;
  <a href="../01-creating-resource-group/">
    ⬅️ Previous Chapter
  </a>
  &nbsp; | &nbsp;
  <a href="../03-create-a-blob-storage/">
    Next Chapter ➡️
  </a>
</p>

<hr>

<h1 align="center">Lab 2: Managing Users and Configuring Role-Based Access Control in Azure</h1>

<h2>📌 Lab Overview</h2>

<p>
This lab explores identity and access management using Microsoft Entra ID and Azure Role-Based Access Control (RBAC). It demonstrates how to create and manage user accounts, organise users into security groups and assign permissions to control access to Azure resources. The lab also explores how role assignments are inherited across resource scopes and how permissions can be tested using a newly created user account.
</p>

<h2>🎯 Lab Objectives</h2>

<ul>
  <li>Create and manage Azure resource groups and virtual networks.</li>
  <li>Configure Microsoft Entra ID security groups.</li>
  <li>Create and manage user accounts within Microsoft Entra ID.</li>
  <li>Add users to security groups to simplify permission management.</li>
  <li>Configure Azure RBAC role assignments at resource group scope.</li>
  <li>Understand role inheritance across Azure resources.</li>
  <li>Configure Temporary Access Pass authentication.</li>
  <li>Test and verify user permissions using a separate account.</li>
</ul>

<hr>

<h2>📁 Task 1: Creating a Resource Group</h2>

<p>
Created a new resource group through the Azure portal, using the name <code>ITUser</code>.
</p>

<p>
This resource group provides a central location for organising the Azure resources used throughout the lab and will act as the scope for the subsequent RBAC role assignment.
</p>

<p align="center">
  <img src="images/2-1-resource-group.png" width="800" alt="Creating an Azure Resource Group">
</p>

<hr>

<h2>🌐 Task 2: Creating a Virtual Network</h2>

<p>
Created a new Azure Virtual Network within the <code>ITUser</code> resource group.
</p>

<p>
Configured the required network settings and initiated the deployment. Once completed, the virtual network was available within the resource group.
</p>

<p>
This resource will be used later to demonstrate how RBAC permissions assigned at resource group scope are inherited by resources contained within it.
</p>

<hr>

<h2>👥 Task 3: Creating a Security Group</h2>

<p>
Navigated to Microsoft Entra ID and created a new security group named <code>readers</code>.
</p>

<p>
The group will be used to organise users who require read-only access to the Azure resources. Using security groups allows permissions to be managed centrally rather than assigning roles individually to each user.
</p>

<p align="center">
  <img src="images/2-2-security-group.png" width="800" alt="Creating a Microsoft Entra Security Group">
</p>

<hr>

<h2>👤 Task 4: Creating a New User Account</h2>

<p>
Navigated to <strong>Microsoft Entra ID → Manage → Users</strong> and selected <strong>New user</strong> to create a user account.
</p>

<p>
Entered the required account information, following the details provided in the lab instructions, to create a new user named <code>Alex</code>.
</p>

<p>
Once the account was created, Alex was available within the Microsoft Entra ID user directory.
</p>

<p align="center">
  <img src="images/2-3-new-user.png" width="800" alt="Creating a New Microsoft Entra User">
</p>

<hr>

<h2>➕ Task 5: Adding the User to a Security Group</h2>

<p>
Opened Alex's user account within Microsoft Entra ID and navigated to the group membership settings.
</p>

<p>
Selected the option to add the user to a group and assigned Alex to the <code>readers</code> security group.
</p>

<p>
This allows Alex to inherit the permissions assigned to the group, making it easier to manage access without assigning individual roles directly to the user.
</p>

<p align="center">
  <img src="images/2-4-added-to-group.png" width="800" alt="Adding Alex to the Readers Security Group">
</p>

<hr>

<h2>🔐 Task 6: Assigning the Reader Role Using Azure RBAC</h2>

<p>
Navigated to the <code>ITUser</code> resource group and opened <strong>Access control (IAM)</strong> to configure role-based permissions.
</p>

<p>
Selected <strong>Roles</strong> and located the built-in <code>Reader</code> role. After reviewing the role details, I selected <strong>Assign</strong> to begin creating a new role assignment.
</p>

<p>
Selected the <code>readers</code> security group as the member and completed the role assignment at the resource group scope.
</p>

<p>
The Reader role provides read-only access to resources within the assigned scope. Because the role was assigned at resource group level, the permissions are inherited by supported resources contained within the group, including the virtual network.
</p>

<p align="center">
  <img src="images/2-5-group-reader.png" width="800" alt="Assigning the Reader Role to the Readers Security Group">
</p>

<hr>

<h2>🧪 Task 7: Testing and Verifying User Permissions</h2>

<p>
To test the configured permissions, I used Microsoft Entra ID authentication methods to configure a <strong>Temporary Access Pass (TAP)</strong> for the <code>readers</code> group.
</p>

<p>
I then navigated to Alex's user account, opened <strong>Authentication methods</strong> and added a Temporary Access Pass.
</p>

<p>
Using the temporary credentials, I signed in to Alex's account to verify that the assigned RBAC permissions were working as expected.
</p>

<p> During testing, I attempted to delete the resource group. The operation was unsuccessful because Alex only had the <code>Reader</code> role, which does not provide permission to modify or delete resources. </p>

<p> This confirmed that the group-based RBAC configuration was restricting the user to read-only access, demonstrating the principle of least privilege. </p>

<p align="center">   <img src="images/2-6-failed-test.png" width="800" alt="Verifying that the Reader Role Prevents Resource Group Deletion"> </p>

<hr>

<h2>📚 Skills Demonstrated</h2>

<ul>
  <li>Microsoft Entra ID user and identity management.</li>
  <li>Security group creation and user membership management.</li>
  <li>Azure Role-Based Access Control (RBAC) configuration.</li>
  <li>Assigning built-in roles at resource group scope.</li>
  <li>Understanding inherited permissions and resource scopes.</li>
  <li>Temporary Access Pass authentication configuration.</li>
  <li>Testing user permissions and troubleshooting access restrictions.</li>
  <li>Applying the principle of least privilege.</li>
</ul>
<hr>

<h3 align="center">📖 Chapter Navigation</h3>

<p align="center">
  <a href="../01-creating-resource-group/">
    ⬅️ Previous Chapter
  </a>
  &nbsp; | &nbsp;
  <a href="../03-create-a-blob-storage/">
    Next Chapter ➡️
  </a>
</p>

<p align="center">
  <a href="../">
    🏠 Return to Main Repository
  </a>
</p>
