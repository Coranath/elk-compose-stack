# Docker Compose Elk Stack
This stack uses docker compose alongside the elastic stack for monitoring logs/files/metrics and systems. This readme should show how to setup and verify each beat alongside the base stack
Part of the stack here can only be tested on a Linux device (the rsyslog in the logstash area) Some can only be tested on a windows device (winlogbeat)
## Configuration files
Due to how much of the setup is based on the YAML/YML files, I reccomend copying the entire folder `elk-compose-stack-v*` or just the elastic folder and removing the `include: - ../spaces-homepage/docker-compose.yml` lines from the `docker-compose.yml` file.
## Pulling and running the ELK images from Iron Bank
Building the hardened ELK and Beats docker images requires creating an [Iron Bank/Repo1/Platform One](https://repo1.dso.mil/) account to access approved base images.
- Create a Repo1 account (https://repo1.dso.mil/users/sign_in) to get access to the public repository of containers. You can register by clicking on the Sign in with Iron Bank SSO button on the sign-in page, followed by the Register button. 
- To get the username/password, go to registry1.dso.mil and sign in using your CAC
- Look for the username in the top right corner and navigate to user profile.
- Input the username and input CLI Secret when it asks for the password
- Perform a docker login into registry1: `docker login registry1.dso.mil` using the above credentials, inside a terminal

### Pull the images from registry1 to your local docker registry
Assuming you successfully logged into registry1 using a `docker login`, use `docker pull <image-name>` The version number can be found in the included .env file under a variable called STACK_VERSION:
## Elasticsearch

    docker pull registry1.dso.mil/ironbank/elastic/elasticsearch/elasticsearch:<elastic-version>

## Kibana
    docker pull registry1.dso.mil/ironbank/elastic/kibana/kibana:<elastic-version>

## Logstash
    docker pull registry1.dso.mil/ironbank/elastic/logstash/logstash:<elastic-version>

## Beats
metricbeat, filebeat, heartbeat, packetbeat

    docker pull registry1.dso.mil/ironbank/elastic/beats/<beat>:<elastic-version>
### Elastic-agent, for Fleet, APM (Application Performance Monitoring) as well as single agent monitoring
Currently, we're using the elastic-agent that's hosted on docker registry rather than the one on ironbank:

    docker pull elastic/elastic-agent:<elastic-version>

If you've come this far without pulling the images, and run docker compose, docker will first check if you have a local repository of images, and pull the indicated image if you do not before starting the container creation process. you must use a terminal that is currently in the directory the `docker-compose.yml` file is stored, or you'll need to edit your command 

    docker compose up
    or
    docker compose -f /path/to/your/docker-compose.yml up # if outside the elastic folder
Add the `-d` flag to run in a detached mode (frees up the terminal). To stop your stack use `docker compose stop` to keep the containers or `docker compose down` to close down and destroy the containers

# Testing
## Containers 
If you use the -d flag in your docker compose command, you can wait until all the containers are spun up. if you didn't, the terminal you're in is going to be filled with logs, which means you need to open another terminal. Use `docker ps` in the terminal to check what containers are available, in our stack, if none of the containers have been changed we should show es01, es02, es03, kibana, logstash, fleet-server, heartbeat, metricbeat, filebeat, packetbeat, a python webapp, and  spaces-homepage. all in all there should be 12 containers running from this stack alone.
## Elasticsearch
The best way I've found to test Elasticsearch is to send it a curl command:

    curl --cacert ./ca.crt -u "username:password" https://localhost:9200
Superuser username is elastic and the password is the one saved in the .env file.

This should return a json object where the line `"tagline" : "You Know, for Search"` can be found. 

To verify that all 3 nodes are currently running another curl command can be used 

    curl --cacert ./ca.crt -u username:password -X GET 'https://localhost:9200/_cluster/stats?&pretty'
Look for `"_nodes":` and verify that there are 3 total. Something similar to this:

    "_nodes": {
        "total": 3,
        "successful": 3,
        "failed": 0
    },
The return object is long, and the nodes section is at the top.

## Testing/Viewing Kibana
Kibana usually uses port 5601 use the browser to connect to kibana here: `https://localhost:5601/` you should run into a warning about continuing forward is unsafe. Accept the risk for the moment and enter the username and password. Currently, version 9.0+ should have a "welcome home" homepage and an elastic logo in the top. 

## Testing and configuring Logstash:
Before testing we need to verify that the files we're using have the correct permissions that logstash will have access to because in versions 9.0+ logstash does not allow you to spin up the logstash container as root. I should provide these files  with the permissions already set up, so the permission update shouldn't be needed, but if it is required, these are the steps to update.

The pipeline file, `pipelines.yml`, as well as the .conf files  will need to allow group/other read permission:

    chmod 644 pipelines/logmaker-pipeline.conf pipelines/rsyslog-pipeline.conf pipelines/pipelines.yml

In addition the directory where the files are being read from, or ingesting (logstash_ingest_data for us), will need execute permissions, and the files should have at least read permissions:

    chmod 755 logstash_ingest_data/
    chmod 655 logstash_ingest_data/*
### Rsyslog (Linux system only)
We have created a pipeline to listen for messages sent from a rsyslog service, so we need to configure Rsyslog to send it's messages to the Logstash endpoint. In our configuration, the pipeline listens on port 10514/udp. If not done already, use the following lines to open the port on the Logstash system's firewall if using docker compose:
      
      ports:
      - 10514:10514/udp
This port should already be open in our configuration. Next copy the config file (70-logstash.conf, located in the pipelines directory) to rsylog.d (requires admin), and restart rsyslogd. To verify if ELK is ingesting rsyslog files, open Kibana, use the dropdown menu to navigate (the three lines in upper left) => Analytics => Discover. verify that the Data view shows logs-* or All logs. in the search bar to the right of Data view search for `rsyslog`

### Logmaker
To test another part of logstash, start up the included logmaker (requires python):
    
    python3 ./logmaker/logmaker.py # still assuming your terminal is in the elastic directory
Then to confirm that it ingested, use the dropdown menu => Elasticsearch => Index Management and verify that `logmaker-summary-<today's date>` is showing.

If you want to add more pipelines, this can be done by adding a .conf file to the `pipelines` folder, adding it to the `volumes` area in in the `logstash` section inside of the `docker-compose.yml` file:

    volumes:
      - "./pipelines/logmaker-pipeline.conf:/usr/share/logstash/config/logmaker-pipeline.conf:ro"
      - "./pipelines/yourPipeline.conf:/usr/share/logstash/config/yourPipeline.conf"

Add it to the `pipelines.yml` file:

    - pipeline.id: logmaker
      path.config: "/usr/share/logstash/config/logmaker-pipeline.conf"
    - pipeline.id: yourPipelineId
      path.config: "/usr/share/logstash/config/yourPipeline.conf"
Configuring and testing these files may depend on your output.
## Setting up and testing Fleet
Fleet should be connected by default, but we need to update the config so that it has authorization. In the dropdown menu, Navigate to Management => Fleet. here you should see at least one agent running and healthy, but in the columns for CPU and Memory it isn't tracking (showing `N/A` instead). Click on Settings, then under `Outputs` look under type column and choose  Elasticsearch and click on the pencil (in the `Actions` column) change "hosts" to the name of the docker container. For this example `https://es01:9200`

Pull the CA Cert from cluster with a terminal command: 
    
    docker compose cp es01:/usr/share/elasticsearch/config/certs/ca/ca.crt .

Get the Fingerprint of the cert with:

    openssl x509 -fingerprint -sha256 -noout -in ./ca.crt | awk -F"=" {' print $2 '} | sed s/://g

the result should look something like: `62DDCABDAFCF73FBB60926B353E682002626E5B7FCF33FD042CBF9590B4D0E4B`

This will be inserted in the "elasticsearch CA trusted fingerprint (optional)" area

We will be adding the certificate authorities into the area where it says "Advanced YAML configuration", but first, we need to convert it into a yml format so it looks like:

    ssl:
      certificate_authorities:
      - |
        -----BEGIN CERTIFICATE-----
        <Cert goes here>
        -----END CERTIFICATE-----
I have included `example-ca.yml` to show an example of what it would look like. Click `accept and apply settings`, then `Save and deploy`. after a few minutes to verify if everything has been done correctly, go back to the "Agents" tab and you should see CPU and Memory being tracked
## APM
To verify APM works, we have a webapp that is used to send some faux errors to the stack. go to web page `localhost:8000` in a new tab (should say APM DEMO in the header) and generate some errors by clicking buttons or entering text and then clicking some buttons. Use dropdown menu => Observability => Applications. This should bring up a page that says "Services" at the top of screen. Click on `my_python_service` and you should see some Activity
## Heartbeat
Use the dropdown menu and go to Observability => Uptime. Currently should be 10 monitors that are checking status of our stack they should all be showing up. To add more monitors to heartbeat, open `heartbeat.yml` under `heartbeat.monitors` add a section starting with -type:\

    heartbeat.monitors:
    - type: http
      schedule: '@every 5s'
      
Use https://www.elastic.co/docs/reference/beats/heartbeat/heartbeat-reference-yml as a reference as I have only really included basic monitors

## Metricbeat
To verify if Metricbeat has been set up and loaded the dashboards automatically, navigate to Analytics => Dashboards and search for Metricbeat. There shoud be some system dashboards `[Metric System] Overview ECS` is a default dashboard that should show CPU, Memory, Disk used and Traffic.

## Filebeat
To setup and verify that filebeat is working, you can navigate with the dropdown to Analytics => Discover, change the Data view to "all logs" search for filebeat in the filter area. As long as it shows items, filebeat should be up. It may be necessary to add some data to fully confirm, so I suggest you use the logmaker script:

    ./logmaker/filebeat_test.sh

Assuming you call this inside the elastic folder. This script is setup to create logs inside the `filebeat_ingest_data` folder. Then you're going to create a data view/index pattern. Navigate using the drop down to Management => Stack Management. Under the left menu find Kibana => Data Views. Click the `+ Create data view` button in the upper right corner under the field `Index pattern` type `filebeat-*` and click `Save data view to Kibana`. Navigate to Analytics => Discover make `filebeat-*` the chosen under the Data view dropdown. To narrow down the fields, search for `message` in the `Search field names` area. you should see the field under `Available fields` drag and drop it onto the table which should show messages with the time, log level(INFO/WARN/ERROR) and a short random message.

## Packetbeat
Navigate to Analytics => Dashboards. Search for `[Packetbeat] Overview ECS` or `[Packetbeat] Flows ECS` and verify that there are updating graphs. These should be preinstalled based on our packetbeat.yml config.

## Winlogbeat (Windows system only)
For ease of use and testing, I have inserted the username and password of this stack into the `winlogbeat.yml` file inside the included `Winlogbeat` folder.
To setup winlogbeat, copy the ca.crt from earlier into the included winlogbeat folder and copy the whole directory into `C:\Program Files`. Open PowerShell as Administrator and cd into that file:

    cd 'C:\Program Files\Winlogbeat'
Then install with the following command:

    .\install-service-winlogbeat.ps1
If script execution is disabled on your system, you'll need to set the execution policy for the current session to run:

    PowerShell.exe -ExecutionPolicy UnRestricted -File .\install-service-winlogbeat.ps1.
Then setup assets by running the following from the installation directory:

    .\winlogbeat.exe setup -e
Startup winlogbeat:

    Start-Service winlogbeat
You can verify if it's running by running this command:

    services.msc

Then verify that winlogbeat is working by Navigating to Analytics => Discover, then search for winlogbeat to make sure there are dashboards.

# Licenses
On first spin up, the stack is running on either a trial or free license. To update this Navigate to Management => Stack Management in the left menu, scroll down and navigate to Stack => License Management. Click on `Update license` add one of the inculded licenses here and click `Upload` if everything worked correctly, you should see it say that the license is active with an expiration date

# Spaces, Roles, and Users
## Spaces
Spaces create a way to separate and organize different parts Kibana with a single Kibana installation. Each "space" can hold saved objects, different use cases, and projects, allowing saved objects to be distinct. You can navigate to where you're able to create a space in two ways. First, by clicking on the letter underneath the elastic logo in the top left corner (by default its a green "D") then click on "manage spaces". Second by navigating using the menu to Management => Stack Management => Kibana => Spaces. Here a space can be created with with the `create space` button in the upper right
## Roles/Users
To create a role/user, navigate using the menu to Magagement => Stack Management => Security => Roles/Users and click the `Create role` or `Create user` button in the upper right hand corner. You are able to assign users to roles, and assign roles to spaces. If a user/role has not been assigned a space, Kibana will not allow the user the ability to continue into the space, and ask for the user to sign in again
# Saved Objects (Dashboards/Visualizations)
It is possible to save dashboards (alongside other pieces of visualization) outside of the stack, so if/when a stack is broken down and the volumes are deleted, you can import an object and not have to rebuild it from the ground up. this is especially handy with dashboards, due to how long a custom one can be to create.

This is located inside of Stack Management under Kibana => Saved Objects. Here you're able to import an object from a file saved in a storage space outside the stack, export an object to save as a file outside the stack, as well as share an object with another space. 
### Export
In Saved Objects, check whichever objects you wish to save, click on the export button to the right of the search bar and name the object.
### Import
In Saved Objects, in the upper right, next to refresh, click Import. Select the file, and choose the import options, then click import on the bottom right
### Copy from Space to other Spaces
Under the object you wish to share to another space, click under the action column (three dots) and click share to spaces