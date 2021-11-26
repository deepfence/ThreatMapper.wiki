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