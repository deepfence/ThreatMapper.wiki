In self-managed or on-premise Kubernetes environment, Deepfence agents are installed on the Kuberentes master and the slave nodes. The Deepfence management console is installed separately outside of the ECS cluster.

## Deepfence Console

The Deepfence management console is installed separately outside of the Kubernetes cluster according to the standard instructions.

## Deepfence Agents

We deploy the Deepfence agent across the desired Kubernetes slave nodes, and the Kubernetes master node. The following steps are to be performed on the Kubernetes master node:

1. Start deepfence agent (replace `x.x.x.x` with the IP address of the Management Console and `C8TtyEtNB0gBo1wGhpeAZICNSAaGWw71BSdS2kLELY0` with api key)
```shell script
helm repo add deepfence https://deepfence-helm-charts.s3.amazonaws.com/threatmapper
helm show readme deepfence/deepfence-agent
helm show values deepfence/deepfence-agent

# helm v2
helm install deepfence/deepfence-agent \
    --name=deepfence-agent \
    --set managementConsoleIp=x.x.x.x \
    --set deepfenceKey=C8TtyEtNB0gBo1wGhpeAZICNSAaGWw71BSdS2kLELY0

# helm v3
helm install deepfence-agent deepfence/deepfence-agent \
    --set managementConsoleIp=x.x.x.x \
    --set deepfenceKey=C8TtyEtNB0gBo1wGhpeAZICNSAaGWw71BSdS2kLELY0
```
4. Verify that agents are running:
   * `kubectl get pods -n deepfence`
   * `kubectl get daemonset -n deepfence`
   * `kubectl describe daemonset deepfence-agent -n deepfence`
5. Deleting deepfence agents
```shell script
# helm v2
helm delete --purge deepfence-agent
# helm v3
helm delete deepfence-agent
```