The quickest and easiest way to install the Deepfence Management Console is to use the pre-built Deepfence images.  These instructions use pre-built Deepfence ThreatMapper containers from [DockerHub](https://hub.docker.com/u/deepfenceio).


## Prerequisites

Feature       | Requirements (Docker) | Requirements (Kubernetes) 
------------- | ----------------------| -------------------------
CPU: No of cores | 4 | 3 nodes, 2 cores each
RAM | 16 GB | 3 nodes, 8 GB each
Disk space | 120 GB minimum | 120 GB minimum
Telemetry and data from Deepfence Sensors | Port 8000, firewalled | Port 8000, firewalled
Administrative and API access | Port 443, firewalled | Port 443, firewalled
Docker binaries | *Version 18.03 or later* |
Docker-compose binary | *[Version 1.20.1](https://github.com/docker/compose/releases/tag/1.20.1)* |

Larger deployments, managing 250 or more production nodes, will require additional CPU and RAM resources.  

The quickest way to get started is to [deploy on a single Docker host](#install-the-deepfence-management-console---single-docker-host).  For enterprise-scale deployments, managing 1000+ production nodes, the ThreatMapper Console should be [deployed on a Kubernetes cluster](#install-the-deepfence-management-console---kubernetes-cluster) of 3 or more nodes.

You should secure (firewall) the sensor port (8000) and admin port (443) so that only authorized hosts can connect.

## Install the Deepfence Management Console - Single Docker Host

The following instructions explain how to get started with a docker-based install on a single host system:
  
1. Download the file [docker-compose.yml](https://github.com/deepfence/ThreatMapper/blob/master/deployment-scripts/docker-compose.yml) to the system that will host the Console

    ```shell script
    wget https://github.com/deepfence/ThreatMapper/blob/master/deployment-scripts/docker-compose.yml
    ```

2. Execute the following command to install and start the Console

    ```shell script
    docker-compose -f docker-compose.yml up -d
    ```

### Next Steps

1. Open the Console in a browser (https://x.x.x.x):
    
    ![Initial Login](https://github.com/deepfence/ThreatMapper/blob/master/images/df-reg-1.png)

2. Register a new account. Once one user has been registered, additional users are added by invitation from an admin user:

    ![Account Registration](https://github.com/deepfence/ThreatMapper/blob/master/images/df-reg-2.png)
    
    Account Registration details are private to your Management Console, and are not shared with Deepfence or other third parties.

3. Obtain the Deepfence API key from the console. Go to `Settings` -> `User Management` and make note of the API key; you will need it when deploying the Deepfence sensors. 

Once the Console has started, it will begin to acquire the Threat Intel feed data; this can take several minutes, or up to an hour.  You can check the status on the Console, at `Settings` -> `Diagnosis`; look for the **System Status** report.

For more information, read the ['Advanced Installation Notes'](https://github.com/deepfence/ThreatMapper/wiki/Management-Console-Additional-Installation-notes)

### Removing the Deepfence Management Console

Remove the Deepfence Management Console as follows:

```shell script
    docker-compose -f docker-compose.yml down
```

## Install the Deepfence Management Console - Kubernetes Cluster

The following instructions explain how to install the Deepfence ThreatMapper console on a Kubernetes Cluster, and configure external access to the Console.  For detailed instructions, see [Console](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-console) and [Router](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-router) notes.

1. Install OpenEBS storage ([other storage methods](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-console#install-deepfence-console-helm-chart) are supported):

    ```shell script
    # helm v2
    helm install --name openebs --namespace openebs --repo "https://openebs.github.io/charts" openebs --set analytics.enabled=false
    
    # helm v3
    kubectl create ns openebs
    helm install openebs --namespace openebs --repo "https://openebs.github.io/charts" openebs --set analytics.enabled=false
    ```
    
    Wait (```-w```) for the openebs pods to start up:
    
    ```shell script
    kubectl get pods -o wide --namespace openebs -w
    ```

2. Install the metrics server (if necessary)

    If the metrics server is not already installed (```kubectl get deployment metrics-server -n kube-system```), install as follows:

    ```shell script
    kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.5.0/components.yaml
    ```

3. Install the Deepfence Console

    ```shell script
    helm repo add deepfence https://deepfence-helm-charts.s3.amazonaws.com/threatmapper
    ```

    Install the console:

    ```shell script
    # helm v2
    helm install deepfence/deepfence-console --name=deepfence-console
    
    # helm v3
    helm install deepfence-console deepfence/deepfence-console
    ```

    Wait for the pods to start up:

    ```shell script
    kubectl get pods -o wide -w
    ```

    For advanced installation, you can edit the helm chart values as described in the [Helm Chart - detailed setup](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-console#install-deepfence-console-helm-chart).

4. Optional: enable external access with the ```deepfence-router``` package:

    Deploy deepfence-router:

    ```shell script
    # helm v2
    helm install deepfence/deepfence-router --name=deepfence-router
    
    # helm v3
    helm install deepfence-router deepfence/deepfence-router
    ```

    Wait for the cloud platform to deploy an external load-balancer:

    ```shell script
    kubectl get --namespace default svc -w deepfence-router
    ```

    For advanced installation, you can edit the helm chart values as described in the [Helm Chart - detailed setup](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-router#install-deepfence-router-helm-chart).

### Next Steps

Refer to the [Next Steps](#next-steps) notes for the Docker install, above.

### Removing the Deepfence Management Console

To remove the Deepfence Management Console, refer to the notes in the [Router](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-router) and [Console](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-console) documentation.