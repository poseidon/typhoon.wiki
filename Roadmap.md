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
* Remove reliance on rkt (won't do)
  * ~Use docker image format, rather than ACI format~ (done) 
* ~kube-dns to CoreDNS~ (done, v1.11.0)
* ~heapster to metrics server (aggregation can be turned on with an option to allow metrics-server)~
* Network Policy is available already
  * Include important policies out of the box? (maybe, perhaps users should do this, don't wanna impose)
* ~New Operating Systems~
  * ~Fedora CoreOS~ (done)
  * ~Flatcar Linux~ (done)
* Storage
  * ~Allow users to explore flexvolume plugins on their own~ (done)
  * ~AWS EBS CSI provider~ (works)
  * ~GCP GPD CSI provider~ (works)
  * ~DigitalOcean CSI provider~ (works)
  * Consider writing guides. Downside is that this effectively means maintaining examples publicly and folks will inevitably ask for support which is undesired. In any case, CSI works.
  * We intentionally do not add cloud-provider integrations. They were built into core (later regretted), poorly implemented, require an unsavory level of security access, and enable anti-patterns (service type `LoadBalancer`). Nearly everything they're used for can be solved in better ways.
* Scale testing platform
* ~Remove reliance on rkt-fly~ (wait and see, this may not be worth it 04/2018, won't do 11/2018)
  * ~Kubelet - runs with rkt-fly and the gcr.io hyperkube~
  * ~etcd - ~investigate why etcd-wrapper is still using rkt-fly~ rkt-fly is needed for signal propagation~
* Alternative container runtimes
  * Block until well-supported under Fedora CoreOS


  
