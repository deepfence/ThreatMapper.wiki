# Building the Deepfence Management Console and Deepfence Sensors from Source

## Prerequisites

Build host:
* 16 Gb RAM, 4 cores to build and run the Deepfence Management Console
* Packages: build tools, golang, docker, docker-compose
  * Ubuntu/Debian: `apt install build-essential golang-go docker.io docker-compose`

If necessary, enable docker for the user account that will build the Deepfence containers:

```shell script
sudo usermod -aG docker $USER # start new shell, or 'su $USER' for group change to take effect
```

## Building the Container Images

```shell script
git clone https://github.com/deepfence/ThreatMapper.git
cd ThreatMapper
./build.sh
```

The build process will create a number of container images, and store these in your local Docker repository.

# Installing and Running the Management Console

## Running the Deepfence Management Console on the local machine

```shell script
cd ThreatMapper/deployment-scripts
docker-compose -f docker-compose.yml up -d
```

Once started, you can point a web browser at `https://--IP-ADDRESS---/` to register a first user on the Deepfence Management Console.

To stop the Deepfence Management Console:

```shell script
docker-compose -f docker-compose.yml down
```

## Installing and Running the Management Console in a Kubernetes Cluster

**Important:** Review the standard [Installation Instructions](https://github.com/deepfence/ThreatMapper/wiki/Installing-the-Management-Console#install-the-deepfence-management-console---kubernetes-cluster) first. Do so before you proceed to install your custom build of the Management console.

1. Prepare the cluster, installing the storage driver and metrics service

    Follow the instructions to install the OpenEBS storage and metrics server: [Installation Instructions](https://github.com/deepfence/ThreatMapper/wiki/Installing-the-Management-Console#install-the-deepfence-management-console---kubernetes-cluster)

2. Push your images to a suitable repository

    ```shell script
    ACC=myorg             # the name of the dockerhub account 
    docker login -u $ACC  # log in to the account
    
    for IMG in \
        deepfence_api_ce \
        deepfence_diagnosis_ce \
        deepfence_discovery_ce \
        deepfence_elastic_ce \
        deepfence_fetcher_ce \
        deepfence_redis_ce \
        deepfence_router_ce \
        deepfence_ui_ce \
        deepfence_vulnerability_mapper_ce
    do
        docker tag deepfenceio/$IMG $ACC/$IMG:latest
        docker push $ACC/$IMG:latest
    done
    ```

3. Install your Management Console

    Refer to the instructions to install the [Console](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-console), noting the steps to create and edit the values file so that it references your repository:

    ```shell script
    helm repo add deepfence https://deepfence-helm-charts.s3.amazonaws.com/threatmapper

    # Create the values file
    helm show values deepfence/deepfence-console > deepfence_console_values.yaml
    ```

    Edit the `deepfence_console_values.yaml` file, replacing the `image: repository:` value to point to your repository, and making any other changes as needed.

    Install the management console:

    ```shell script
    # helm v2
    helm install -f deepfence_console_values.yaml deepfence/deepfence-console --name=deepfence-console

    # helm v3
    helm install -f deepfence_console_values.yaml deepfence-console deepfence/deepfence-console
    ```

4. Optional: enable external access with the `deepfence-router` package:

    Refer to the the instructions to install the [Router](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-router), typically as follows:
   
    ```shell script
    # helm v2
    helm install deepfence/deepfence-router --name=deepfence-router
    
    # helm v3
    helm install deepfence-router deepfence/deepfence-router
    ```
# Installing and Using the Deepfence Sensors

## Pushing the Deepfence Sensor Agent

The build process creates both the containers for the Management Console and the containers (`deepfence_agent_ce` and `deepfence_discovery_ce`) for the Deepfence Sensor agent.  The agent should be installed on the production systems you wish to monitor.

First, push the agent containers to a remote repository, so that they can be installed on the remote production systems.  For example, the following instructions may be used to push the agent containers to a dockerhub repository:

```shell script
 ACC=myorg             # the name of the dockerhub account 
 docker login -u $ACC  # log in to the account
 
 docker tag deepfenceio/deepfence_agent_ce $ACC/deepfence_agent_ce
 docker push oweng/deepfence_agent_ce
 
 docker tag deepfenceio/deepfence_discovery_ce $ACC/deepfence_discovery_ce
 docker push oweng/deepfence_discovery_ce
```

## Deploying the Deepfence Sensor Agent

The Sensor agent may be deployed on a number of different systems (see [Wiki: Deploying Sensors](https://github.com/deepfence/ThreatMapper/wiki#deepfence-sensors)).  For each installation process, you will need:

* The Deepfence Management Console IP address and API Key
* Access to port 5000 on the console IP address from the production systems
* A modification to the installation script (helm chart, etc) to reference your sensor agent build

For example, to deploy the new sensor agent on a Kubernetes platform using helm:

```shell script
helm repo add deepfence https://deepfence-helm-charts.s3.amazonaws.com/threatmapper

helm show values deepfence/deepfence-agent > deepfence_agent_values.yaml

# You will need to update the following values:
#   image:name and image:clusterAgentImageName - change the account to point to your images
#   managementConsoleIp and deepfenceKey - specify your IP and API key value
vim deepfence_agent_values.yaml

helm install -f deepfence_agent_values.yaml deepfence-agent deepfence/deepfence-agent
```

Allow a few seconds for the containers to pull and deploy in your Kubernetes environment.

# TroubleShooting

### When using Minikube (possibly other platforms), the deepfence-agent does not start

Running `kubectl get pods -n deepfence` gives output similar to:

```
NAME                                      READY   STATUS              RESTARTS   AGE
deepfence-agent-8lxng                     0/1     ContainerCreating   0          3m14s
deepfence-cluster-agent-d86cd4df8-c4fz2   1/1     Running             0          3m14s
```

Running `kubectl describe pod -n deepfence deepfence-agent-8lxng` reveals:

```
  Warning  FailedMount  30s (x8 over 3m14s)  kubelet            MountVolume.SetUp failed for volume "containerd-sock" : hostPath type check failed: /run/containerd/containerd.sock is not a socket file
```

**Solution:** edit `deepfence_agent_values.yaml` and set `containerdSock` to be `"false"`.  Redeploy the agent using:

```shell script
helm delete deepfence-agent
helm install -f deepfence_agent_values.yaml deepfence-agent deepfence/deepfence-agent
```