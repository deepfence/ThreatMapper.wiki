The quickest and easiest way to install the ThreatMapper Management Console is to use the pre-built images.  These instructions use pre-built ThreatMapper containers from [DockerHub](https://hub.docker.com/u/deepfenceio).

You can install the Management Console on a single Docker host or in a dedicated Kubernetes cluster.

## Install the ThreatMapper Management Console - Single Docker Host

The following instructions explain how to get started with a docker-based install on a single host system:

1. Prepare the host by installing the necessary docker and docker-compose packages. [Increase Virtual Memory settings](https://www.elastic.co/guide/en/elasticsearch/reference/current/vm-max-map-count.html) as required by the ElasticSearch component:

    ```shell script
    sudo sysctl -w vm.max_map_count=262144
    ```
  
2. Download the file [docker-compose.yml](https://github.com/deepfence/ThreatMapper/blob/master/deployment-scripts/docker-compose.yml) to the system that will host the Console

    ```shell script
    wget https://github.com/deepfence/ThreatMapper/raw/master/deployment-scripts/docker-compose.yml
    ```

3. Execute the following command to install and start the Console

    ```shell script
    docker-compose -f docker-compose.yml up --detach
    ```

Now proceed to the [Initial Configuration](Console-Initial-Configuration).

Delete the ThreatMapper Management Console as follows:

```shell script
docker-compose -f docker-compose.yml down
```

## Install the ThreatMapper Management Console - Kubernetes Cluster

The following instructions explain how to install the ThreatMapper console on a Kubernetes Cluster, and configure external access to the Console.  For detailed instructions, see [Console](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-console) and [Router](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-router) notes.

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

3. Install the ThreatMapper Console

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

Now proceed to the [Initial Configuration](Console-Initial-Configuration).

To remove the ThreatMapper Management Console, refer to the notes in the [Router](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-router) and [Console](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-console) documentation.