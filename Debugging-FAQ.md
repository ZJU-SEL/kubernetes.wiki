Under construction.

Tips that may help you debug why Kubernetes isn't working.

## General

### Check logs

TODO: log location by distribution: /var/log, /tmp, journalctl

TODO: turning on verbose logging: https://github.com/golang/glog

### Check Docker state directly

```
sudo docker ps -a
```

## By symptom

* **Pod is in state `Waiting` forever**
* kubecfg cannot reach apiserver: KUBERNETES_MASTER, KUBE_MASTER_IP
* kubecfg hangs forever
  * Ensure all components running: apiserver, controller, scheduler, etcd, kubelets
  * Ensure all k8s components have --etcd_servers set correctly on the command line

## Networking problems

TODO 

## Other provider-specific issues

TODO
