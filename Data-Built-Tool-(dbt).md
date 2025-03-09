Follow this guide to get your GCP project ready for dbt development.

_Only one person per group needs to go through the setup._

### Part 1: Create a VM for running dbt
1. From the GCP Console, navigate to the VM instances page
1. Choose the Create Instance option
1. For the Name, give it a descriptive name such as dbt01
1. For the Region, choose us-central1 (Iowa)
1. For the Zone, choose Any
1. Choose General Compute and E2
1. For machine type, choose e2-medium (2 vCPU, 1 core, 4 GB memory)
1. In the OS and storage section, change the size of the disk from 10 GB to 30 GB
1. Accept all other defaults
1. Click Create to create your VM. The cost should say $27.46 / month. 

### Part 2: Reserve static IP for your VM
1. From the GCP Console, navigate to the IP addresses page
1. Choose the Reserve External Static IP option
1. For the Name, give it a descriptive name such as dbt01
1. For Network Service Tier, choose Standard
1. For IP version, choose IPv4
1. For Type, choose Regional
1. For Region, choose us-central1
1. For Attach To, choose your VM from the drop down
1. Click Reserve
