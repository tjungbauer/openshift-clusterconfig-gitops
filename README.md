[![Linting](https://github.com/tjungbauer/openshift-clusterconfig-gitops/actions/workflows/linting.yml/badge.svg)](https://github.com/tjungbauer/openshift-clusterconfig-gitops/actions/workflows/linting.yml)

# openshift-clusterconfig-gitops 

This repository demonstrates the usage of OpenShift-GitOps and a secrets manager like Sealed Secrets or Hashicorp Vault.  
The focus lies on main cluster configuration.

This repository is never to be considered as finished ever, since new cluster configuration may happen at any time. 

## Initialize

Before gitops can be used some basic setup must be done. A shell script has been prepared to do that for you:

1. Deploy the OpenShift GitOps operator: 
```
./init_GitOps.sh
```

This will deploy the Red Hat GitOps operator, the Argo CD instance, and the Application of Applications.

After that first install, Argo CD reconciles its own operator and instance. The desired state is `fleet-inventory/management-cluster/values/openshift-gitops.yaml`, component `openshift-gitops`. Sync Application `cfg-management-cluster-openshift-gitops` to apply later changes. The fleet does not sync automatically. 

NOTE: Hashicorp Vault is as of today installed only. Nothing else is done yet.

2. Download the Sealed Secret certificate for this specific cluster.

The following script will store the certificate into ~/.bitnami/
```
./scripts/sealed_secrets/get-sealed-secret-key.sh
```

## Help Charts Repository

Most Helm Charts can be found at: https://charts.stderr.at/ 

