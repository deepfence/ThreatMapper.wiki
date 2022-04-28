Your production workloads are managed using ThreatMapper Sensors.  The ThreatMapper Sensors are implemented as lightweight containers which monitor activity, discover workloads and retrieve manifests.  They communicate with the ThreatMapper Management Console over TLS, using the URL and API key.

A single ThreatMapper Console can manage multiple workload types, and on-premise and cloud deployments simultaneously.

## Before you Begin

Before you install the Sensors, obtain the Management Console URL and API key as described in the [Initial Configuration](Console-Initial-Configuration).

You should take care to install the sensor version that matches your Management Console version, as compatibility across versions is not guaranteed.

## Installing the ThreatMapper Sensors

ThreatMapper sensors can be installed in Kubernetes or Docker platforms:

 * [Kubernetes](Installing-Sensors-in-Kubernetes): ThreatMapper sensors are deployed as a daemonset in the Kubernetes cluster, using a helm chart.
 * [Docker](Installing-Sensors-in-Docker): ThreatMapper sensors are deployed as a lightweight container on Linux-based Docker hosts.

Sensors can also be installed on various production platforms that are based on either Kubernetes or Docker:

 * [Amazon ECS](Installing-Sensors-in-Amazon-ECS): ThreatMapper sensors are deployed as a daemon service using a task definition.
 * [AWS Fargate](Installing-Sensors-in-Amazon-Fargate): ThreatMapper sensors are deployed as a sidecar container, using a task definition.
 * [Google Kubernetes Engine](Installing-Sensors-in-Google-Kubernetes-Engine): ThreatMapper sensors are deployed as a daemonset in the GKE cluster.
 * [Azure Kubernetes Service](Installing-Sensors-in-Azure-Kubernetes-Service): ThreatMapper sensors are deployed as a daemonset in the AKS cluster.
 * [Bare-Metal or Virtual Machines](Installing-Sensors-in-Bare-OS): ThreatMapper sensors are deployed on Linux hosts within a lightweight Docker runtime.
