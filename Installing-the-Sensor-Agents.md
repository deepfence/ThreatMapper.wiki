Your production workloads are managed using ThreatMapper Sensors.  The ThreatMapper Sensors are implemented as lightweight containers which monitor activity, discover workloads and retrieve manifests.  They communicate with the ThreatMapper Management Console over TLS, using the URL and API key.

A single ThreatMapper Console can manage multiple workload types, and on-premise and cloud deployments simultaneously.

## Before you Begin

Before you install the Sensors, obtain the Management Console URL and API key as described in the [Initial Configuration](Console-Initial-Configuration).

## Installing the ThreatMapper Sensors

The following production platforms are supported by ThreatMapper sensors:

   * [Amazon ECS](Installing-Sensors-in-Amazon-ECS): sensor agents are deployed as a daemon service using a task definition
   * [AWS Fargate](Installing-Sensors-in-Amazon-Fargate): 
   * [Google Kubernetes Engine](Installing-Sensors-in-Google-Kubernetes-Engine)
   * [Azure Kubernetes Service](Installing-Sensors-in-Azure-Kubernetes-Service)
   * [On-Premise Kubernetes Cluster](Installing-Sensors-in-Kubernetes-(Self-managed-or-on-premise))
   * [Kubernetes Helm Charts](Installing-Sensors-in-Kubernetes-Helm-Chart)
   * [Bare-Metal or Virtual Machines](Installing-Sensors-in-Bare-OS)

