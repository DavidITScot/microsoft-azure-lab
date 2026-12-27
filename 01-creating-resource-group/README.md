<h1>Creating A Resource Group & Adding A Resource</h1>

<h2>Introduction</h2>
This lab will explore at creating a resource group in Azure and adding a VM resource to the group. 

<h2>Task 1: Creating a resource group</h2>
To create one, I typed Resource groups into the Azure portal search bar, selected it from the results and clicked + Create. I then chose my subscription, entered a name for the resource group <code>IntroAzureRG</code> and selected a region <code>Central US</code>, before clicking Review + create and then Create.

<h2>Task 2: Creating a VM</h2>
I opened my resource group and clicked + Create, then typed virtual machine into the search bar and clicked Create on the Virtual machine option. After filling in the VM details, such as its name, region, image, size and sign-in details, I clicked Review + create and then Create to deploy it.

<h2>Task 3: Verify resource is in resource group</h2>
To confirm the virtual machine had been created in the correct place, I searched for Resource groups in the Azure portal and opened my resource group. On the Overview page, I checked that the virtual machine appeared in the list of resources, along with the related resources Azure uses with it, such as the network interface and disk
