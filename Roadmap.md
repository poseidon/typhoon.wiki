# Roadmap

### Major Developments

Priority Order

* ~Deprecate self-hosted etcd~ (done)
* ~Docker 1.12 to 17.09~ (done)
* ~Calico 3.x series~ (done)
* ~Container Linux Config customization via terraform-provider-ct v0.2.1~ (done, except bare-metal)
* Network Policy is available already. Include important policies out of the box (security).
* Internal tooling and automation for faster Typhoon releases 
* ~Plumb etcd scraping into addon/prometheus~
* Remove any reliance on rkt or rkt-fly
  * Kubelet - runs with rkt-fly and the gcr.io hyperkube
  * etcd - ~investigate why etcd-wrapper is still using rkt-fly~ rkt-fly is needed for signal propagation
  * bootkube - runs an ACI instead of a docker image (undesired dependency on quay)
* kube-dns to CoreDNS
* Cloud provider integrations
  * Mitigate security flaws present in usages of cloud-provider integrations
  * Enable persistent storage
  * Service type LoadBalancer is an anti-pattern. Non-goal.
* Scale testing platform
* New Operating Systems
  * fedora-cloud
* Experiment with alternative container runtimes
  * CRI-O
* New platforms
  * QEMU/KVM, libvirt
* Worker pools on Digital Ocean (maybe)


  
