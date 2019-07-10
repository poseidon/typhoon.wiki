# Roadmap

### Major Developments

Priority Order

* ~Deprecate self-hosted etcd~ (done)
* ~Docker 1.12 to 17.09~ (done)
* ~Calico 3.x series~ (done)
* ~Calico available on every platform~ (done)
* ~Container Linux Config customization via terraform-provider-ct v0.2.1~ (done)
* Internal tooling and automation for faster Typhoon releases
* ~Scrape etcd to enable Prometheus alerts and Grafana dashboard~ (done)
* ~Terraform v0.12 migration~ (done)
* Remove reliance on rkt
  * bootkube - runs an ACI instead of a docker image
* ~kube-dns to CoreDNS~ (done, v1.11.0)
* ~heapster to metrics server (aggregation can be turned on with an option to allow metrics-server)~
* Network Policy is available already
  * Include important policies out of the box? (maybe, perhaps users should do this, don't wanna impose)
* ~New Operating Systems~
  * ~Fedora Atomic~
  * Flatcar Linux (~AWS~, ~bare-metal~, Google Cloud, DigitalOcean)
* Provide a compelling story for storage
  * ~Allow users to explore flexvolume plugins on their own~ (done)
  * Explore CSI
    * DigitalOcean CSI provider works ok
  * We still intentionally do not add cloud-provider integrations. They were built into core (later regretted), poorly implemented, require an unsavory level of security access, and enable anti-patterns (service type `LoadBalancer`)
* Scale testing platform
* ~Remove reliance on rkt-fly~ (wait and see, this may not be worth it 04/2018, won't do 11/2018)
  * ~Kubelet - runs with rkt-fly and the gcr.io hyperkube~
  * ~etcd - ~investigate why etcd-wrapper is still using rkt-fly~ rkt-fly is needed for signal propagation~
* Worker pools on Digital Ocean (maybe)
* Alternative container runtimes
  * Block well-supported under CoreOS Fedora


  
