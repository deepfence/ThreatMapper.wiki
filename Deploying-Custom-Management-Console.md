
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