In Amazon ECS, the deepfence agents are deployed as a daemon service using task definition. The Deepfence management console is installed separately outside of the ECS cluster.

## Deepfence Console

The Deepfence management console is installed separately outside of the ECS cluster according to the standard instructions.

## Deepfence Agents

1. Give IAM permissions for ECS task execution role to access this secret as outlined [here](https://aws.amazon.com/blogs/compute/introducing-private-registry-authentication-support-for-aws-fargate/).
2. Create new task definition for deepfence agent and deploy the service by following the steps outlined in [ECS - Deepfence Agent](https://github.com/deepfence/ThreatMapper/wiki/Amazon-ECS-Deployment-Deepfence-Agent).