Tips that may help you debug why Kubernetes isn't working.

## General

### Check logs

TODO: log location by distribution

### Check Docker state directly

```
sudo docker ps -a
```

## By symptom

* **Pod is in state `Waiting` forever**