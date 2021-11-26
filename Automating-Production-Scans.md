Vulnerabilities may be introduced into your production platforms at any point.  A new application or update may bring new application dependencies that introduce new vulnerabilities.  Similarly, new or updated monitoring agents, networking components or other infrastructure changes can introduce vulnerabilities.  Changes in the application topology, such as promoting a service from internal dev traffic to external Internet traffic, can change ThreatMapper's risk-of-exploit score for a vulnerability.

Most significantly, new vulnerabilities can be discovered in existing components at any time.  An update that passed all vulnerability scans when it was deployed may still contain issues that are discovered weeks, months or years afterwards.

ThreatMapper can scan your production platforms periodically, using the most up-to-date threat feeds at each time.  This enables ThreatMapper to catch changes in application components and topology, and to find recently-disclosed vulnerabilities in components that are already deployed.


## Automating ThreatMapper

The results of automated scans are added to the **Vulnerability Scans** report, and can be raised through any configured (Notification)[Configuring-Notifications] method.


### Periodically Running Scans ("cron")

**TODO - needs documentation** - How to add a periodic scan for a cluster etc?


### Invoking Scans using the API

The Deepfence APIs (including ThreatMapper and ThreatStryker) are documented here: [docs.deepfence.io](https://docs.deepfence.io).


### Scanning Workloads before Deployment

ThreatMapper can be invoked during the build process for a workload, commonly referred to as CI (Continuous Integration).  For more information, check out the (Scanning in the CI Pipeline)[Scan-CI] documentation.

ThreatMapper can scan registries, looking for vulnerabilities in containers.  Scans can be invoked manually, or can run periodically against the registry.  For more information, check out the (Scanning Registries)[Scanning Registries] documentation.


### Scanning Nodes before Deployment

**TODO - needs documentation**: ThreatMapper can scan new nodes as they are added to the infrastructure, and can prevent these nodes from becoming active if they fail the scan:
 * Instance is started by elastic platform e.g. AWS 
 * Instance contains ThreatMapper agent as a component
 * When instance starts, agent self-registers with management console.  
 * Management console notices a new instance has been added and schedules a scan (using streaming API - details to be documented)
 * Once the scan has completed, if it is deemed to have failed (admin defines pass or fail criteria), the management console can delete the new node (using preconfigured credentials)

