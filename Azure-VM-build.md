Zone-resilient Azure virtual machines using the Azure portal an ARM template 

1. Sign in to the Azure portal. 

2. In the Azure portal, search for and select Virtual machines and, on the Virtual 
machines blade, click + Add. 

3. On the Basics tab of the Create a virtual machine blade, specify the following 
settings (leave others with their default values): 
   Setting Value 
Subscription - the name of the Azure subscription you will be using 

Resource group - the name of a new resource group? 

Virtual machine name - ???????

Region - select one of the regions that support availability 
zones and where you can provision Azure virtual machines 

Availability options - Availability zone

Availability zone - 1

Image - Windows Server 2019 Datacenter - Gen1

Azure Spot instance - No

Size - Standard D2s v3

Username - ??????

   Setting Value 
Password - ?????????

Public inbound ports - None

Would you like to use an existing Windows Server license? - No

4. Click Next: Disks > and, on the Disks tab of the Create a virtual machine blade, 
specify the following settings (leave others with their default values): 
   Setting Value 
OS disk type - Standard HDD

Enable Ultra Disk compatibility - No

5. Click Next: Networking > and, on the Networking tab of the Create a virtual 
machine blade, click Create new below the Virtual network textbox. 

6. On the Create virtual network blade, specify the following settings (leave others 
with their default values): 
   Setting Value 
Name - ????????

Address range - 10.80.0.0/20

Subnet name - ????????

Subnet range 10.80.0.0/24

7. Click OK and, back on the Networking tab of the Create a virtual 
machine blade, specify the following settings (leave others with their default 
values): 
   Setting Value 
Subnet - ?????????

Public IP - default

NIC network security group - basic

Accelerated networking - Off

Inbound Ports - None

Place this virtual machine behind an existing load balancing solution? - No

8. Click Next: Management > and, on the Management tab of the Create a 
virtual machine blade, specify the following settings (leave others with their 
default values): 
   Setting Value 
Boot diagnostics - Enable with custom storage account

Diagnostics storage account - accept the default value 

9. Note: If necessary, select an existing storage account in the dropdown list. 
Record the name of the storage account. 

10. Click Next: Advanced >, on the Advanced tab of the Create a virtual 
machine blade, review the available settings without modifying any of them, and 
click Review + Create. 

11. On the Review + Create blade, click Create. 

12. On the deployment blade, click Template.