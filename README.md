# Sample Helm repository

This repository contains a chart that creates a namespace and an NGINX Deployment.
The chart source is in `sample-app/`; `index.yaml` and `sample-app-0.1.0.tgz`
are the files served by the Helm repository.

```sh
helm repo add sample http://10.162.75.64/sample-helm-repo
helm repo update
helm install demo sample/sample-app --namespace default
kubectl get deployment -n sample-app
```

The Helm release is stored in the existing `default` namespace. The chart creates
the separate `sample-app` namespace for the Deployment. Override it with
`--set namespace=another-name` if needed. Use a namespace that does not already
exist, because Helm manages the namespace as part of this release; uninstalling
the release deletes it and its contents.

After changing the chart, rebuild the repository with Helm:

```sh
helm package sample-app --destination .
helm repo index .
```
