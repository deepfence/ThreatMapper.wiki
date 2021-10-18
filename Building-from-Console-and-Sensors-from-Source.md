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

To install and run the Management Console on a Kubernetes Cluster:

1. Push the appropriate images to a suitable repository
2. Refer to the instructions to install the [Console](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-console), noting the steps to create and edit the ```values``` file so that it references your repository and images.  Install the Console
2. Repeat with the instructions to install the [Router](https://github.com/deepfence/ThreatMapper/tree/master/deployment-scripts/helm-charts/deepfence-router), noting the steps to create and edit the ```values``` file so that it references your repository and images.  Install the Router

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
* Modification of the installation script (helm chart, etc) to reference your sensor agent build

For example, to deploy the new sensor agent on a Kubernetes platform using helm:

```shell script

cd ThreatMapper/deployment-scripts/helm-charts

# You will need to update the following values:
#   image:name and image:clusterAgentImageName - change the account to point to your images
#   managementConsoleIp and deepfenceKey - specify your IP and API key value
vim deepfence-agent/values.yaml 

helm install deepfence-agent deepfence-agent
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

`kubectl describe pod -n deepfence deepfence-agent-8lxng` reveals:

```
  Warning  FailedMount  30s (x8 over 3m14s)  kubelet            MountVolume.SetUp failed for volume "containerd-sock" : hostPath type check failed: /run/containerd/containerd.sock is not a socket file
```

**Solution:** edit `deepfence-agent/values.yaml` and set `containerdSock` to be `"false"`.  Redeploy the agent using:

```shell script
 helm delete deepfence-agent
 helm install deepfence-agent deepfence-agent
```