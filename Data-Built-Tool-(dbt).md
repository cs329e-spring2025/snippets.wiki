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

### Part 8: Configure the Compute Engine service account (once per group)
_This section is needed to grant the necessary permissions to your VM so that dbt can access BigQuery and Dataproc_
1. From the GCP console, navigate to the IAM page
1. Edit the Compute Engine default service account 
1. Grant it the Owner role (instead of Editor) and save the changes
1. Navigate to the Service Accounts page
1. Locate your Compute Engine default service account and under Actions, select the Manage keys option
1. Create a new key in JSON format
1. Save the private key to your local machine as `cs329e-sp2025.json` and share the file with your partner

### Part 9: Configure dbt (once per person)
1. In VS Code, create a .dbt folder in your home directory
1. Create a file `cs329e-sp2025.json` in your .dbt folder 
1. Copy and paste the contents of the private key from Part 8 into this file
1. Save the file
1. Open the terminal and run: `dbt init jaffle_shop` from your python virtual environment
1. Enter `1` for bigquery
1. Enter `2` for service_account
1. Enter the path to your keyfile when prompted. For example, `/home/scohen/.dbt/cs329e-sp2025-dbt.json`
1. Enter your project id. If you don't know it, open the GCP Console and copy the project id that shows up on the Welcome page
1. Enter `jaffle_shop` for the dataset  
1. Enter `1` for number of threads
1. Accept the default value for the `job_execution_timeout_seconds`
1. Enter `1` for US

The last line from the previous command should look similar to:
```
21:35:13  Profile jaffle_shop written to /home/scohen/.dbt/profiles.yml using target's profile_template.yml and your supplied values. Run 'dbt debug' to validate the connection.
```

### Part 10: Test your dbt configuration (once per person)
1. `cd jaffle_shop`
1. `dbt debug`

The output from dbt debug should look like this:
```
(dbt-env) scohen@dbt01:~/jaffle_shop$ dbt debug
23:24:15  Running with dbt=1.9.3
23:24:15  dbt version: 1.9.3
23:24:15  python version: 3.11.2
23:24:15  python path: /home/scohen/dbt-env/bin/python3
23:24:15  os info: Linux-6.1.0-31-cloud-amd64-x86_64-with-glibc2.36
23:24:16  Using profiles dir at /home/scohen/.dbt
23:24:16  Using profiles.yml file at /home/scohen/.dbt/profiles.yml
23:24:16  Using dbt_project.yml file at /home/scohen/jaffle_shop/dbt_project.yml
23:24:16  adapter type: bigquery
23:24:16  adapter version: 1.9.1
23:24:16  Configuration:
23:24:16    profiles.yml file [OK found and valid]
23:24:16    dbt_project.yml file [OK found and valid]
23:24:16  Required dependencies:
23:24:16   - git [OK found]

23:24:16  Connection:
23:24:16    method: service-account
23:24:16    database: cs329e-sp2025
23:24:16    execution_project: cs329e-sp2025
23:24:16    schema: jaffle_shop
23:24:16    location: US
23:24:16    priority: interactive
23:24:16    maximum_bytes_billed: None
23:24:16    impersonate_service_account: None
23:24:16    job_retry_deadline_seconds: None
23:24:16    job_retries: 1
23:24:16    job_creation_timeout_seconds: None
23:24:16    job_execution_timeout_seconds: 300
23:24:16    timeout_seconds: 300
23:24:16    client_id: None
23:24:16    token_uri: None
23:24:16    dataproc_region: None
23:24:16    dataproc_cluster_name: None
23:24:16    gcs_bucket: None
23:24:16    dataproc_batch: None
23:24:16  Registered adapter: bigquery=1.9.1
23:24:18    Connection test: [OK connection ok]

23:24:18  All checks passed!
```

### Part 11: Update profiles.yml (once per person)
1. Open `profiles.yml` from your .dbt folder
1. Update the location field from `US` to `us-central1`
1. Save the file

### Part 12: Run the dbt jaffle_shop project (once per person)
_It's also worth taking a look at the SQL scripts in this project. You'll find them in the models/example folder 
1. `cd jaffle_shop`
1. `dbt run`

The previous command runs all the scripts in the models folder. The output should look like this:
```
(dbt-env) scohen@dbt01:~/jaffle_shop$ dbt run
23:30:56  Running with dbt=1.9.3
23:30:57  Registered adapter: bigquery=1.9.1
23:30:57  Unable to do partial parsing because saved manifest not found. Starting full parse.
23:30:59  Found 2 models, 4 data tests, 491 macros
23:30:59  
23:30:59  Concurrency: 1 thread (target='dev')
23:30:59  
23:31:01  1 of 2 START sql table model jaffle_shop.my_first_dbt_model .................... [RUN]
23:31:04  1 of 2 OK created sql table model jaffle_shop.my_first_dbt_model ............... [CREATE TABLE (2.0 rows, 0 processed) in 2.82s]
23:31:04  2 of 2 START sql view model jaffle_shop.my_second_dbt_model .................... [RUN]
23:31:05  2 of 2 OK created sql view model jaffle_shop.my_second_dbt_model ............... [CREATE VIEW (0 processed) in 0.94s]
23:31:05  
23:31:05  Finished running 1 table model, 1 view model in 0 hours 0 minutes and 5.72 seconds (5.72s).
23:31:05  
23:31:05  Completed successfully
23:31:05  
23:31:05  Done. PASS=2 WARN=0 ERROR=0 SKIP=0 TOTAL=2
(dbt-env) scohen@dbt01:~/jaffle_shop$
```
Now open BQ Studio and you should see a jaffle_shop dataset with a table and view. <br>

### Part 13: Edit profiles.yml
1. From VS Code, open `jaffle_shop/dbt_project.yml` and replace the last line of the file from `+materialized: view` to `+materialized: table` 
1. Save the file
1. Re-run the command `dbt run` in the terminal 

The output should indicate that dbt has created two tables. 

Go back to BQ Studio and verify that dbt has replaced the jaffle_shop view with a table. 

If you were able to see the expected output, it means that your dbt environment is configured for running SQL models. 

We now have to configure it for running Python models.  

### Part 14: Create a bucket and enable Dataproc API (once per group)
1. From the GCP console, navigate to the Cloud Storage page
1. Create a new bucket in us-central1 for storing the logs from the Dataproc service. Make sure the bucket is in the us-central1 region. 
1. Navigate to the Dataproc page and select the enable APIs option

### Part 15: Update profiles.yml (once per person)
1. From VS Code, open `~/.dbt/profiles.yml` and add in the lines X, Y, Z:
```
jaffle_shop:
  outputs:
    dev:
      method: service-account
      keyfile: /home/scohen/.dbt/cs329e-sp2025.json 
      dataset: jaffle_shop
      job_execution_timeout_seconds: 300
      job_retries: 1
      location: us-central1
      priority: interactive
      project: <YOUR_PROJECT_ID>
      threads: 3
      type: bigquery
      submission_method: serverless
      dataproc_batch:
        runtime_config:
          container_image: us-central1-docker.pkg.dev/solution-workspace/docker-repo/dataproc-vertexai:v3
      dataproc_region: us-central1
      gcs_bucket: <YOUR_GCS_BUCKET>
  target: dev
```
Note that the section starting from `submission_method:` to `gcs_bucket:` is new. Make sure you preserve the line indentation and replace `<YOUR_PROJECT_ID>` and `<YOUR_GCS_BUCKET>` with your own values. 

### Part 16: Test your dbt Python configuration
1. `cd jaffle_shop`
1. `dbt debug`

The output should look similar to:
``` 
(dbt-env) root@dbt:~/jaffle_shop# dbt debug
01:23:12  Running with dbt=1.8.7
01:23:12  dbt version: 1.8.7
01:23:12  python version: 3.11.2
01:23:12  python path: /root/dbt-env/bin/python3
01:23:12  os info: Linux-6.1.0-26-cloud-amd64-x86_64-with-glibc2.36
01:23:13  Using profiles dir at /root/.dbt
01:23:13  Using profiles.yml file at /root/.dbt/profiles.yml
01:23:13  Using dbt_project.yml file at /root/jaffle_shop/dbt_project.yml
01:23:13  adapter type: bigquery
01:23:13  adapter version: 1.8.2
01:23:13  Configuration:
01:23:13    profiles.yml file [OK found and valid]
01:23:13    dbt_project.yml file [OK found and valid]
01:23:13  Required dependencies:
01:23:13   - git [OK found]

01:23:13  Connection:
01:23:13    method: service-account
01:23:13    database: cs378-fa2024
01:23:13    execution_project: cs378-fa2024
01:23:13    schema: jaffle_shop
01:23:13    location: us-central1
01:23:13    priority: interactive
01:23:13    maximum_bytes_billed: None
01:23:13    impersonate_service_account: None
01:23:13    job_retry_deadline_seconds: None
01:23:13    job_retries: 1
01:23:13    job_creation_timeout_seconds: None
01:23:13    job_execution_timeout_seconds: 1800
01:23:13    timeout_seconds: 300
01:23:13    client_id: None
01:23:13    token_uri: None
01:23:13    dataproc_region: us-central1
01:23:13    dataproc_cluster_name: None
01:23:13    gcs_bucket: cs378-fa2024-dataproc
01:23:13    dataproc_batch: {'runtime_config': {'container_image': 'us-central1-docker.pkg.dev/solution-workspace/docker-repo/dataproc-vertexai:v3'}}
01:23:13  Registered adapter: bigquery=1.8.2
01:23:14    Connection test: [OK connection ok]

01:23:14  All checks passed!
(dbt-env) root@dbt:~/jaffle_shop# 
```

### Part 17: Enable Private Google Access on subnetwork (once per group) 
1. From the GCP Console, open the VPC page
1. Under VPC networks, select the default network
1. Click on the Subnets tab and locate the default subnet in us-central1
1. From the Subnet details page, click Edit to edit the default subnet
1. Change the Private Google Access option from off to on and save the changes

### Part 18: Create your first Python model (once per person)
1. Create a python file in the `jaffle_shop/models/examples` folder called `my_third_dbt_model.py`
1. Copy the contents below into the file:
```
import json, pandas
import vertexai
from vertexai.generative_models import GenerativeModel

region = "us-central1"
model_name = "gemini-2.0-flash-001"
prompt = """Here is a list of names.
I want you to check if the names correspond to real airports. For each real airport, return its name along with 
its icao code, iata code, city, state or province, and country.
Return the results as json.
For example:
{"name": "Los Angeles International Airport": "icao": "KLAX", "iata": "LAX", "city": "Los Angelos", "state": "CA", "co
untry": "United States"},
{"name": "Adak Airport": "icao": "PADK", "iata": "ADK", "city": "Adak Island", "state": "AK", "country": "United State
s"}
Don't return the records which are not valid airports.

Below is the list of names:
"Los Angeles International Airport, United States"
"Adak Airport, United States"
"""

def model(dbt, session):

    dbt.config(materialized="table")
    vertexai.init(location=region)
    model = GenerativeModel(model_name)
    resp = model.generate_content([prompt])
    resp_text = resp.text.replace("```json", "").replace("```", "").replace("\n", "")
    print(resp_text)
    
    json_obj = json.loads(resp_text)
    df_airports = session.createDataFrame(json_obj) 
    return df_airports
```

### Part 19: Run your first Python model
1. Edit the `~/.dbt/profiles.yml` and change `job_execution_timeout_seconds: 300`
 to `job_execution_timeout_seconds: 1800`
1. `cd jaffle_shop`
1. `dbt run --select my_third_dbt_model` (It should take 5-6 minutes to run. Meanwhile, go to Part 12 to check the running job.)

The output should look similar to this:
```
01:54:09  Running with dbt=1.8.7
01:54:10  Registered adapter: bigquery=1.8.2
01:54:10  Found 3 models, 4 data tests, 479 macros
01:54:10  
01:54:11  Concurrency: 1 threads (target='dev')
01:54:11  
01:54:11  1 of 1 START python table model jaffle_shop.my_third_dbt_model ................. [RUN]
01:54:11  BigQuery adapter: Submitting batch job with id: cb247ad5-106e-44a8-b8a2-392785997b3b
```

### Part 20: Review the output from running the Python model
1. From the GCP console, navigate to the Batches Dataproc page
1. Click on the running job to see the output
1. Wait 5-6 minutes and the job should complete successfully. 

```
(dbt-env) root@dbt:~/jaffle_shop# dbt run --select my_third_dbt_model
01:52:03  Running with dbt=1.8.7
01:52:04  Registered adapter: bigquery=1.8.2
01:52:05  Found 3 models, 4 data tests, 479 macros
01:52:05  
01:52:05  Concurrency: 1 threads (target='dev')
01:52:05  
01:52:05  1 of 1 START python table model jaffle_shop.my_third_dbt_model ................. [RUN]
01:52:06  BigQuery adapter: Submitting batch job with id: 4c8029d0-13e5-498e-9dee-c0b8147ac4f7
01:57:57  1 of 1 OK created python table model jaffle_shop.my_third_dbt_model ............ [OK in 351.31s]
01:57:57  
01:57:57  Finished running 1 table model in 0 hours 5 minutes and 51.73 seconds (351.73s).
01:57:57  
01:57:57  Completed successfully
01:57:57  
01:57:57  Done. PASS=1 WARN=0 ERROR=0 SKIP=0 TOTAL=1
(dbt-env) root@dbt:~/jaffle_shop#
```

### Part 21: Configure the firewall (once per group)
1. Edit `/etc/ssh/sshd_config`, replacing the line `#GatewayPorts no` to `GatewayPorts yes`.
1. Run the command: `service sshd restart`

### Part 22: Generate dbt documentation for your project (once per person)
1. from VS Code, run `cd ~/jaffle_shop`
1. `dbt docs generate` 

The output should look like:
```
02:10:39  Running with dbt=1.8.7
02:10:40  Registered adapter: bigquery=1.8.2
02:10:40  Found 3 models, 4 data tests, 479 macros
02:10:40  
02:10:41  Concurrency: 1 threads (target='dev')
02:10:41  
02:10:41  Building catalog
02:10:43  Catalog written to /home/scohen/jaffle_shop/target/catalog.json
```

### Part 23: Generate dbt documentation for your project (once per person)
3. `dbt docs serve --port 8181`
The output should look like this:
```
dbt docs serve --port 8181
02:13:25  Running with dbt=1.8.7
Serving docs at 8181
To access from your browser, navigate to: http://localhost:8181



Press Ctrl+C to exit.

```

### Part 24: Create the SSH tunnel
1. On your laptop, download and install the [google cloud SDK](https://cloud.google.com/sdk/docs/install-sdk)
1. Open a terminal/command prompt (depending on whether you're running OSX or Windows) 
1. Run `gcloud init` to initialize the SDK. Be sure to authenticate with your gmail account and select your project id when prompted
1. For Mac OS, run the following command to set up your SSH tunnel: `gcloud compute ssh dbt --project cs378-fa2024 --zone us-central1-c -- -NL 8181:localhost:8181` (Make sure to add your project id instead of `cs378-fa2024`)
 For Windows OS use this instead `gcloud compute ssh dbt --project cs378-fa2024 --zone us-central1-c -- -L 8181:localhost:8181` (Make sure to add your project id instead of `cs378-fa2024`)
1. Open a browser window and navigate to localhost:8181
1. You should see the generated DBT documentation for the jaffle_shop project
1. If you click on the green circle on the right-hand corner of the page, you should see the lineage graph of your 3 dbt models

### Part 25: Shutting down your VM (once per group)
_To make our GCP credits last as long as possible, stop your VM when your group is not using it._
1. Go to the Compute Engine page on the GCP console
1. Select your instance and click Stop to shut down your VM
1. When you want to restart, go back to this page and click Start. It should take a few seconds to start back up. 

### Part 26: Resuming your Work (once per group)
1. Go to the Compute Engine page on the GCP console
1. Select your instance and click Start to start up your VM
1. Open VS Code and reconnect to your VM
1. Open a Terminal and run `source dbt-env/bin/activate`
