The quickest and easiest way to install the Deepfence Management Console is to use the pre-built Deepfence images.  These instructions use pre-built Deepfence ThreatMapper containers from [DockerHub](https://hub.docker.com/u/deepfenceio).


## Prerequisites

Feature       | Requirements
------------- | ----------------- 
CPU: No of cores | 4
RAM | 16 GB
Disk space | At-least 120 GB
Telemetry and data from Deepfence Sensors | Port 8000, firewalled
Administrative and API access | Port 443, firewalled
Docker binaries | *Version 18.03 or later*
Docker-compose binary | *[Version 1.20.1](https://github.com/docker/compose/releases/tag/1.20.1)*

Larger deployments, managing 250 or more production nodes, will require additional CPU and RAM resources.  For enterprise-scale deployments, managing 1000+ production nodes, the ThreatMapper Console should be deployed on a Kubernetes cluster of 3 or more nodes.

You should secure (firewall) the sensor port (8000) and admin port (443) so that only authorized hosts can connect.

## Install the Deepfence Management Console

The following instructions explain how to get started with a docker-based install on a single host system:
  
1. Download the file [docker-compose.yml](deployment-scripts/docker-compose.yml) to the system that will host the Console
2. Execute the following command to install and start the Console

    ```shell script
    docker-compose -f docker-compose.yml up -d
    ```

3. Open the Console in a browser (https://x.x.x.x):

![Initial Login](https://github.com/deepfence/ThreatMapper/blob/master/images/df-reg-1.png)

Register a new account. Once one user has been registered, additional users are added by invitation from an admin user:

![Account Registration](https://github.com/deepfence/ThreatMapper/blob/master/images/df-reg-2.png)

Account Registration details are private to your Management Console, and are not shared with Deepfence or other third parties.

4. Obtain the Deepfence API key from the console. Go to `Settings` -> `User Management` and make note of the API key; you will need it when deploying the Deepfence sensors. 

Once the Console has started, it will begin to acquire the Threat Intel feed data; this can take several minutes, or up to an hour.  You can check the status on the Console, at `Settings` -> `Diagnosis`; look for the **System Status** report.

For more information, read the ['Advanced Installation Notes'](https://github.com/deepfence/ThreatMapper/wiki/Management-Console-Additional-Installation-notes)
