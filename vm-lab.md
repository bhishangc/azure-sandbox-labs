\# VM create and delete lab



Goal: create a small Linux VM in Azure, connect to it, then delete it and everything it created.



\## What I did

\- Created an Ubuntu 24.04 VM (size Standard\_B2s\_v2) in Australia East

\- Connected to it using SSH

\- Deleted the VM, its disk, network card and public IP

\- Deleted the leftover network security group (NSG) and virtual network (VNet)

\- Checked the resource group was empty



\## What I learned

\- Deleting a VM does not always delete everything it created, so check for leftovers

\- A public IP left behind keeps costing money

\- Delete when finished, not just stop

