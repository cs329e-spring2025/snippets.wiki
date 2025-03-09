Follow this guide to get your GCP project ready for dbt development.

_Note that certain sections are to be done only once per group, which others require each partner to go through the steps._

### Part 1: Create a shared VM for running dbt (once per group)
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

### Part 2: Reserve a static IP for your shared VM (once per group)
1. From the GCP Console, navigate to the IP addresses page
1. Choose the Reserve External Static IP option
1. For the Name, give it a descriptive name such as dbt01
1. For Network Service Tier, choose Standard
1. For IP version, choose IPv4
1. For Type, choose Regional
1. For Region, choose us-central1
1. For Attach To, choose your VM from the drop down
1. Click Reserve

### Part 3: Generate an SSH key (once per person)
1. On your local machine, go to [this link](https://cloud.google.com/compute/docs/connect/create-ssh-keys#create_an_ssh_key_pair) and choose the option based on the OS that you're running
1. Run the command you copied in a terminal or command prompt, depending on whether you are running OSX/Linux or Windows<br>
For example: 
`ssh-keygen -t rsa -f ~/.ssh/dbt01 -C scohen`
1. Leave the passphrase empty and hit return to continue
1. Hit return to confirm the empty passphrase <br>
The output should look similar to:
```
$ ssh-keygen -t rsa -f ~/.ssh/dbt01 -C scohen
Generating public/private rsa key pair.
Enter passphrase for "/Users/scohen/.ssh/dbt01" (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /Users/scohen/.ssh/dbt01
Your public key has been saved in /Users/scohen/.ssh/dbt01.pub
The key fingerprint is:
SHA256:8y9XJoIFORFT9QCNmGzB4f1vkZ3VKfMnEFOs1KVBgsM scohen
The key's randomart image is:
+---[RSA 3072]----+
|       o*@o**=+..|
|       .XoE o*ooo|
|       ..o.o.+o.o|
|          ....+oo|
|        So  . +oo|
|        .o. ..oo.|
|          .. +o  |
|          ....   |
|           o.    |
+----[SHA256]-----+
```

### Part 4: Add SSH Key in order to access the shared VM from your local machine (once per person)
1. From the GCP Console, navigate to the Metadata Compute Engine page
1. Choose the SSH-keys option
1. Click Edit and then click Add Item
1. Open your public SSH key file (dbt.pub) and copy and paste the contents into the text file
1. Click Save

### Part 5: Create SSH config file (once per person)
1. Open your .ssh folder (where you created your ssh keys in Part 3)
1. Create a text file in this folder called `config`. If you already have an existing config file, you can just append to it
1. Copy and paste the following text into your file, replacing the IP address (35.206.85.221) with your external static IP address of your VM. Replace the username (scohen) with your own username. Your username should be the same as the name that's included in your public key. Replace the IdentityFile path (~/.ssh/dbt01) with the actual file path to your private key file. 
```
Host dbt01
    HostName 35.206.85.221
    User scohen
    Port 22
    IdentityFile ~/.ssh/dbt01
```

### Part 6: Bring up VS Code on your local machine (once per person)
1. Download and install VS Code on your local machine (if you don't already have it)
1. In VS Code, open the Extensions window and search for the Remote SSH extension
1. Install the Remote SSH extension
1. Open a Remote Window and choose Connect to Host
1. Select dbt01 from the drop-down menu
1. Select Continue when prompted to connect to the VM
1. Once connected, click on the Explorer option to bring up your home directory in the explorer review
1. If prompted, select Yes, I trust the authors

### Part 7: Install dbt on your shared VM (once per group)
1. From the View menu, select Terminal to open a terminal
1. Type the following commands into the terminal: <br> 
```
sudo apt-get update
sudo apt install git -y
sudo apt install python3
sudo apt install python3.11-venv -y
sudo python3 -m venv dbt-env
source dbt-env/bin/activate
pip install dbt-bigquery
dbt --version
```
The output from the last command should look similar to this: <br>
```
(dbt-env) scohen@dbt01:~$ dbt --version
Core:
  - installed: 1.9.3
  - latest:    1.9.3 - Up to date!

Plugins:
  - bigquery: 1.9.1 - Up to date!


(dbt-env) scohen@dbt01:~$ 
```
