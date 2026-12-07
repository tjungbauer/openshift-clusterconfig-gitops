# fleet: entry point of fleet-inventory

An app-of-apps that creates the ApplicationSets, the same way as `base/`:

```text
init_app_of_apps            installed once with Helm, creates the Application fleet-applicationsets
  applicationsets           values for helper-argocd, one ApplicationSet per cluster
    Applications            one per component and cluster, see fleet-inventory/
```

`helper-argocd` 2.0.48 or newer is required.

## Install

Either automatically with the **init_GitOps.sh** script or manually: 
```bash
helm upgrade --install --dependency-update --namespace openshift-gitops \
  --values fleet/init_app_of_apps/values.yaml \
  fleet-app-of-apps fleet/init_app_of_apps
```

## Add a cluster

In `applicationsets/values.yaml`, add the cluster to `argocd_projects` and copy one entry below
`applicationsets:`, with its name and the path of its `cluster.yaml`. Then wait for sync or sync manually `fleet-applicationsets`.
