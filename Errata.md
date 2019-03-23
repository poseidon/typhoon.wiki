# Errata

Inconsistencies or known issues on platforms that Typhoon cannot yet directly address.

## AWS

* Switching from spot workers to on-demand workers in-place is [not possible](https://github.com/terraform-providers/terraform-provider-aws/issues/4320)
* Network Load Balancers don't support `dualstack`

## Azure

* Azure *virtual* networks must have non-overlapping IPv4 CIDRs (e.g. 10.0.0.0/20 for the 1st cluster, 10.0.16.0/20 for the 2nd cluster, etc). You cannot just use 10.0.0.0/16 for all clusters. 
* Calico and Network Policy are not available on Azure. Azure [does not allow](https://docs.projectcalico.org/v3.1/reference/public-cloud/azure) traffic with unknown source IPs.
* To SSH to workers, you must agent-forward SSH to a controller and then to the worker's private IP.
* Azure scale set instances use a (rather bothersome) multiple disk setup. We choose not to add a managed `/dev/sdc` data disk to workers. `disk_size` only affects controllers.
* Additional worker pools must use the same region as the cluster (advanced).
* Azure clusters use availability sets and fault domains, but modern notions of zones within regions are still being introduced. Azure clusters are not multi-zonal like AWS and GCP clusters.
* Azure blocks outbound ICMP
* Azure node to node networking bandwidth is not up to par with AWS and GCP. It's possible to choose certain machine types with adequate networking.
* Azure Low Priority instances provide no grace period for shutdown cleanup and node deletion. NotReady nodes will accumulate. With many NotReady nodes, Kubernetes safety mechanisms will prevent eviction from NotReady nodes. Requires an admin to cleanup NotReady nodes.
* Worker nodes that are evicted do not always delete themselves from the Kubernetes cluster as they should due to a [race](https://github.com/rkt/rkt/issues/3838) in rkt. Sometimes, manual `kubectl delete NODE` is needed.
* IPv6 addresses aren't available at the Standard SDK level
* Multi-zone regions are still in preview. Typhoon clusters are regional on other providers, but still zonal on Azure

### UX

* Azure load balancer UI doesn't show which instances in a backend pool are passing or failing health checks.
* Azure scale set UI doesn't show adequate details about instances (e.g. private IP, health, disks)
* Azure credentials expire often, requiring re-running `az login` or touching active directory.

### Terraform

* Removing a cluster requires two runs of `terraform apply`. Deleting the network and NICs takes too long.

## Bare-Metal

None

## DigitalOcean

* Creating a cluster requires re-running `terraform apply`. The DigitalOcean API often reports `Error creating firewall: POST https://api.digitalocean.com/v2/firewalls: 500 Server was unable to give you a response` the first time.
* Calico and Network Policy are not available on DigitalOcean. DigitalOcean [does not allow](https://github.com/poseidon/typhoon/issues/11) IP tunneling protocol firewall rules.
* etcd disk fsync latency is above normal thresholds (except with quite large droplets). Benchmarks show DigitalOcean does use SSDs, but there may be ineffective I/O throughput isolation between tenants and lots of jitter. No other platform has these problems, even bare-metal with spinning disks is more consistent/preferred.

## Google Cloud

* kube-apiserver uses 443 instead of 6443. Google Cloud [TCP Proxy](https://cloud.google.com/load-balancing/docs/tcp/) load balancers don't allow port 6443 and TCP/UDP load balancers (legacy, regional) would be a [non-starter](https://issuetracker.google.com/issues/67366622) for multi-master.
* `kubectl` commands `logs`, `exec`, and `port-forward` disconnect after 300 seconds. 

### Terraform

* Removing a cluster requires two runs of `terraform apply`. Deleting the network takes too long.
