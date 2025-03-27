Follow this guide to get your environment set up for dbt on Google Cloud. 

_Note that certain sections of the guide are to be done once per group, while others require each person to go through the steps on their own machine. Those details will be given in the section header, enclosed in parenthesis._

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

### Part 3: Generate an SSH key pair (once per person)
1. On your local machine, go to [this link](https://cloud.google.com/compute/docs/connect/create-ssh-keys#create_an_ssh_key_pair) and choose the option based on the OS that you're running
1. Make sure you have a `.ssh` folder in your home directory, otherwise create one. 
1. Run the command you copied in a terminal or command prompt, depending on whether you are running OSX/Linux or Windows<br>
For example: 
`ssh-keygen -t rsa -f ~/.ssh/dbt01 -C scohen`<br>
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
1. Open your public SSH key file (dbt.pub) inside `.ssh` folder and copy and paste the contents into the text file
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

### Part 7: Install git and python on your shared VM (once per group)
1. From the View menu, select Terminal to open a terminal
1. Type the following commands into the terminal: <br> 
```
sudo apt-get update
sudo apt install git -y
sudo apt install python3
sudo apt install python3.11-venv -y
```

### Part 8: Install dbt on your shared VM (once per person)
```
python3 -m venv dbt-env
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

### Part 9: Configure the Compute Engine service account (once per group)
_This section is needed to grant the necessary permissions to your VM so that dbt can access BigQuery and Dataproc_
1. From the GCP console, navigate to the IAM page
1. Edit the Compute Engine default service account 
1. Grant it the Owner role (instead of Editor) and save the changes
1. Navigate to the Service Accounts page
1. Locate your Compute Engine default service account and under Actions, select the Manage keys option
1. Create a new key in JSON format
1. Save the private key to your local machine as `cs329e-sp2025.json` and share the file with your partner

### Part 10: Configure dbt (once per person)
1. In VS Code, create a .dbt folder in your home directory
1. Create a file `cs329e-sp2025.json` in your .dbt folder 
1. Copy and paste the contents of the private key from Part 8 into this file
1. Save the file
1. Open the terminal and run: `dbt init jaffle_shop` from your python virtual environment
1. Enter `1` for bigquery
1. Enter `2` for service_account
1. Enter the path to your keyfile when prompted. For example, `/home/scohen/.dbt/cs329e-sp2025.json`
1. Enter your project id. If you don't know it, open the GCP Console and copy the project id that shows up on the Welcome page
1. Enter `jaffle_shop` for the dataset  
1. Enter `1` for number of threads
1. Accept the default value for the `job_execution_timeout_seconds`
1. Enter `1` for US

The last line from the previous command should look similar to:
```
21:35:13  Profile jaffle_shop written to /home/scohen/.dbt/profiles.yml using target's profile_template.yml and your supplied values. Run 'dbt debug' to validate the connection.
```

### Part 11: Test your dbt configuration (once per person)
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

### Part 12: Update profiles.yml (once per person)
1. Open `profiles.yml` from your .dbt folder
1. Update the location field from `US` to `us-central1`
1. Save the file

### Part 13: Run the dbt jaffle_shop project (once per person)
_It's also worth taking a look at the SQL scripts in this project. You'll find them in the `models/example` folder_ 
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

### Part 14: Edit profiles.yml
1. From VS Code, open `jaffle_shop/dbt_project.yml` and replace the last line of the file from `+materialized: view` to `+materialized: table` 
1. Save the file
1. Re-run the command `dbt run` in the terminal 

The output should indicate that dbt has created two tables. 

Go back to BQ Studio and verify that dbt has replaced the jaffle_shop view with a table. 

If you were able to see the expected output, it means that your dbt environment is configured for running SQL models. 

We now have to configure it for running Python models.  

### Part 15: Create a bucket and enable Dataproc API (once per group)
1. From the GCP console, navigate to the Cloud Storage page
1. Create a new bucket in us-central1 for storing the logs from the Dataproc service. Make sure the bucket is in the us-central1 region. 
1. Navigate to the Dataproc page and select the enable APIs option

### Part 16: Update profiles.yml (once per person)
1. From VS Code, open `~/.dbt/profiles.yml` and add in the lines X, Y, Z:
```
jaffle_shop:
  outputs:
    dev:
      method: service-account
      keyfile: /home/<YOUR_USERNAME>/.dbt/cs329e-sp2025.json 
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
Note that the section starting from `submission_method` to `gcs_bucket` is new. Make sure you preserve the line indentation and replace `<YOUR_PROJECT_ID>` and `<YOUR_GCS_BUCKET>` with your own values. 

### Part 17: Test your dbt Python configuration
1. `cd jaffle_shop`
1. `dbt debug`

The output should look similar to:
``` 
(dbt-env) scohen@dbt01:~/jaffle_shop$ dbt debug
21:53:28  Running with dbt=1.9.3
21:53:28  dbt version: 1.9.3
21:53:28  python version: 3.11.2
21:53:28  python path: /home/scohen/dbt-env/bin/python3
21:53:28  os info: Linux-6.1.0-31-cloud-amd64-x86_64-with-glibc2.36
21:53:31  Using profiles dir at /home/scohen/.dbt
21:53:31  Using profiles.yml file at /home/scohen/.dbt/profiles.yml
21:53:31  Using dbt_project.yml file at /home/scohen/jaffle_shop/dbt_project.yml
21:53:31  adapter type: bigquery
21:53:31  adapter version: 1.9.1
21:53:31  Configuration:
21:53:31    profiles.yml file [OK found and valid]
21:53:31    dbt_project.yml file [OK found and valid]
21:53:31  Required dependencies:
21:53:31   - git [OK found]

21:53:31  Connection:
21:53:31    method: service-account
21:53:31    database: cs329e-sp2025
21:53:31    execution_project: cs329e-sp2025
21:53:31    schema: jaffle_shop
21:53:31    location: us-central1
21:53:31    priority: interactive
21:53:31    maximum_bytes_billed: None
21:53:31    impersonate_service_account: None
21:53:31    job_retry_deadline_seconds: None
21:53:31    job_retries: 1
21:53:31    job_creation_timeout_seconds: None
21:53:31    job_execution_timeout_seconds: 300
21:53:31    timeout_seconds: 300
21:53:31    client_id: None
21:53:31    token_uri: None
21:53:31    dataproc_region: us-central1
21:53:31    dataproc_cluster_name: None
21:53:31    gcs_bucket: air-travel-dataproc-logs
21:53:31    dataproc_batch: {'runtime_config': {'container_image': 'us-central1-docker.pkg.dev/solution-workspace/docker-repo/dataproc-vertexai:v3'}}
21:53:31  Registered adapter: bigquery=1.9.1
21:53:32    Connection test: [OK connection ok]

21:53:32  All checks passed!
```

### Part 18: Enable Private Google Access on subnetwork (once per group) 
1. From the GCP Console, navigate to the VPC page
1. Under VPC networks, select the default network
1. Click on the Subnets tab and locate the default subnet in us-central1
1. From the Subnet details page, edit the default subnet
1. Turn on Private Google Access and save the change

### Part 19: Create your first Python model (once per person)
1. Create a .py file in the `jaffle_shop/models/examples` folder and name it `my_third_dbt_model.py`
1. Copy the contents below into this file:
```
import json
import vertexai
from vertexai.generative_models import GenerativeModel

region = "us-central1"
model_name = "gemini-2.0-flash-001"
prompt = """Generate a few customer records with the customer's ids and their first and last names. 
Return your answer as json objects with the following schema:
{"id": int, "first_name": string, "last_name": string}
For example:
{"id": 1, "first_name": "Jay", "last_name": "Kreps"},
{"id": 2, "first_name": "Gwen", "last_name": "Shapira"}
"""

def model(dbt, session):

    dbt.config(materialized="table")
    vertexai.init(location=region)
    model = GenerativeModel(model_name)
    resp = model.generate_content([prompt])
    resp_text = resp.text.replace("```json", "").replace("```", "").replace("\n", "")
    print(resp_text)
    
    json_obj = json.loads(resp_text)
    customer_records = session.createDataFrame(json_obj) 
    return customer_records
```

### Part 20: Run your first Python model
1. Edit the `~/.dbt/profiles.yml` and change the `job_execution_timeout_seconds` parameter from 300 to 1800. 
1. `cd jaffle_shop`
1. `dbt run --select my_third_dbt_model` 
1. From the GCP console, navigate to the Dataproc Batches page
1. Click on the running job to see its details. 

It should take ~6 minutes to run the Python model on Dataproc. 

The output should look similar to this:
```
Pulling image us-central1-docker.pkg.dev/solution-workspace/docker-repo/dataproc-vertexai:v3
Image is up to date for sha256:16d53d3a1ea374ca4078f7d00e2d53f2e0dd5ab328964481ec4ff3bb007324d0
Waiting for container log creation
PYSPARK_PYTHON=/opt/miniconda3/bin/python
JAVA_HOME=/usr/lib/jvm/temurin-11-jdk-amd64
SPARK_EXTRA_CLASSPATH=/opt/spark/jars/*
:: loading settings :: file = /etc/spark/conf/ivysettings.xml
[  {"id": 101, "first_name": "Alice", "last_name": "Smith"},  {"id": 102, "first_name": "Bob", "last_name": "Johnson"},  {"id": 103, "first_name": "Charlie", "last_name": "Brown"},  {"id": 104, "first_name": "Diana", "last_name": "Miller"},  {"id": 105, "first_name": "Eve", "last_name": "Davis"}]
```

You may also see several warnings such as WARN TaskSchedulerImpl: Initial job has not accepted any resources. You can ignore those warnings. 

### Part 21: Review the output from running the Python model
1. Once the job has completed successfully, go to the jaffle_shop dataset in BQ 
1. You should see a new table produced by the Python model 
1. Verify that there are a few customer records in the table

If you made it this far, you have successfully verified that your dbt environment can run both SQL and Python models. 

The next section deals with generating documentation for your dbt project, which is one of the nice features of dbt. 

### Part 22: Generate dbt documentation for your project (once per person)
1. from VS Code, run `cd ~/jaffle_shop`
1. `dbt docs generate` 

### Part 23: Configure the firewall (once per group)
1. From VS Code, open the file `/etc/ssh/sshd_config` as root by running `sudo nano /etc/ssh/sshd_config`
1. Replace the line `#GatewayPorts no` with `GatewayPorts yes` and save the file
1. Then restart the ssh service by running: `sudo service sshd restart`

### Part 24: Serve the documentation (once per person)
3. From VS Code, run: `dbt docs serve --port 8181`
The output should look like this:
```
(dbt-env) scohen@dbt01:~/jaffle_shop$ dbt docs serve --port 8181
00:31:11  Running with dbt=1.9.3
Serving docs at 8181
To access from your browser, navigate to: http://localhost:8181



Press Ctrl+C to exit.
```

Note: if your partner has taken port 8181, you can use a different port number (e.g. 8282). 

1. From VS Code, open the Ports tab from the bottom panel and find the "Open in Browser" option in the Forwarded Address section
1. After a few seconds, the dbt documentation shows up:
![dbt jaffle shop docs](https://github.com/cs329e-spring2025/snippets/blob/main/project6/dbt_jaffle_shop_docs.png)
1. Click on the small icon that looks like a graph on the bottom right corner to open the lineage graph:
![dbt jaffle shop lineage](https://github.com/cs329e-spring2025/snippets/blob/main/project6/dbt_jaffle_shop_lineage_graph.png)

If you see the above, you are completely done with your setup. 

### Part 25: Shutting down your VM (once per group)
_To make our GCP credits last for as long as possible, please stop your VM when you're asleep._
1. From the GCP console, navigate to the VM instances page
1. Select your instance and choose the Stop option
1. It takes a few seconds to stop, you don't need to stay on the page 

### Part 26: Resuming your work (once per group)
1. From the GCP console, navigate to the VM instances page
1. Select your instance and choose the Start option
1. Open VS Code and reconnect to your VM
1. Open a new terminal and connect to your Python virtual environment by running `source dbt-env/bin/activate`
