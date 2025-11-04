---

# Open Sovereign AI Cloud Installer

This repository contains installation manifests for Red Hat's Open Sovereign AI Cloud solution.

## Assumptions

This document assumes that you have set your default namespace to the `innabox` namespace:

```bash
oc config set-context --current --namespace innabox
```

## Prerequisites

- A cluster running OpenShift 4.18 or later to which you have administrative access
- [ACM] version 2.13 or later
- [Hosted Control Planes] enabled
- [Ansible Automation Platform] (AAP) operator

    Note that you may need to configure the OperatorGroup for the operator subscription to include the namespace into which you will be installing the OSAIC components.

- [Cert-manager] operator

[acm]: https://www.redhat.com/en/technologies/management/advanced-cluster-management
[hosted control planes]: https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/hosted_control_planes/index
[ansible automation platform]: https://docs.redhat.com/en/documentation/red_hat_ansible_automation_platform/2.5
[cert-manager]: https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/security_and_compliance/cert-manager-operator-for-red-hat-openshift

You will also want some form of secret management solution. Our reference installation assumes that you are using [External Secrets], but that is not a hard requirement.

[external secrets]: https://external-secrets.io/latest/

## Installation

### Clone the repository

Start by cloning the [cloudkit-installer] repository:

```bash
git clone https://github.com/innabox/cloudkit-installer/
```

The rest of the document assumes that you are running commands from with the repository:

```bash
cd cloudkit-installer
```

### Required secrets

You will need to provide the following secrets as part of the installation, either manually or via a secrets management tool such as the External Secrets operator:

- `cluster-fulfillment-ig` -- This secret provides credentials used by the Ansible playbooks.
- `config-as-code-manifest-ig` -- This secret provides the license manifest required by AAP.
- `quay-pull-secret` -- some images are pulled from `quay.io`; it is necessary to provide openshift with valid credentials for this registry.

For the MOC `hypershift2` cluster, these secrets are provided via External Secrets that have already been populated in the Vault.

### Deploy the overlay

Using `oc` in Kustomize mode to deploy the manifests:

```bash
oc apply -k overlays/hypershift2
```

While the fulfillment service and operator deploy relatively quickly, the AAP installation can take upwards of 45 minutes. Things are substantially complete when the `aap-bootstrap` job is able to complete successfully. You can wait for that condition by running:

```bash
oc wait --for condition=Complete=True job/aap-bootstrap
```

## Accessing AAP

You can get the URL for the AAP web ui from the `innabox-aap` route:

```bash
echo https://$(oc get route innabox-aap -o jsonpath='{.spec.host}')
```

The admin username is `admin`. The admin password can be found in the `innabox-aap-admin-password` secret:

```bash
oc extract secret/innabox-aap-admin-password --to -
```

## Interacting with the fulfillment service using the fulfillment cli

For development and testing purposes we provide the `fulfillment-cli` project, a command line tool for interacting with the fulfillment service. This is not intended to the primary mechanism for interacting with the service, but it can be useful if you have not yet developed appropriate integration with your customer-facing tooling.

### Download the fulfillment cli

Start by visiting the [latest GitHub release of the fulfillment cli](https://github.com/innabox/fulfillment-cli/releases/latest/). Download the binary appropriate for your architecture. Assuming you want to install the binary into `$HOME/bin`, you could run something like this:

```bash
curl -SsfL https://github.com/innabox/fulfillment-cli/releases/download/v0.0.5/fulfillment-cli_Linux_x86_64.tar.gz |
  tar -xzvf- -C $HOME/bin fulfillment-cli
```

### Log in

Authenticate to your fulfillment service by running:

```bash
fulfillment-cli login --insecure \
  --address $(oc get route fulfillment-api -o jsonpath='{.spec.host}'):443 \
  --token-script "oc create token fulfillment-admin"
```

This generates a token for the `fulfillment-admin` service account and uses that to authenticate to the fulfillment service.

### Create a Hub

The fulfillment service can interact with one or more management clusters (called "hubs"). Before you can start creating clusters, you need to provide the fulfillment service with appropriate credentials. The easiest way to do that is to run the `scripts/create-hub-access-kubeconfig.sh` script from the `cloudkit-installer` repository. Running this script will generate the file `kubeconfig.hub-access`. You can then register a hub using the `create hub` command:

```bash
fulfillment-cli create hub --id hub-cluster --kubeconfig kubeconfig.hub-access --namespace innabox
```

### Listing available templates

You can list available cluster templates using the `get clustertemplates` command:

```bash
$ fulfillment-cli get clustertemplates
ID                                 TITLE                          DESCRIPTION
ocp_4_17_small                     OpenShift 4.17 small           OpenShift 4.17 with `small` instances as worker nodes.
cloudkit.templates.ocp_4_17_small  Simple OpenShift 4.17 Cluster  This template will build a minimally configured OpenShift 4.17 cluster.
cloudkit.templates.ocp_4_17_small_github  OpenShift 4.17 Cluster + GitHub  This template will build a minimally configured OpenShift 4.17 cluster. It will be configured to support authentication via GitHub.
```

If you have just installed your environment or if you have recently added or removed templates, you will need to wait a bit for them to show up. There is a periodic AAP job that discovers available templates and publishes them to the fulfillment service.

### Viewing a template

You can view a template with by fetching a single template and displaying it in YAML format:

```bash
$ fulfillment-cli get clustertemplate cloudkit.templates.ocp_4_17_small -o yaml
'@type': type.googleapis.com/fulfillment.v1.ClusterTemplate
description: |
  This template will build a minimally configured OpenShift 4.17 cluster.
id: cloudkit.templates.ocp_4_17_small
metadata:
  creation_timestamp: "2025-08-25T19:45:42.857327Z"
parameters:
  - description: |
      The pull secret contains credentials for authenticating to image repositories.
    name: pull_secret
    type: type.googleapis.com/google.protobuf.StringValue
  - description: |
      A public ssh key that will be installed into the `authorized_keys` file of the `core` user on cluster worker nodes.
    name: ssh_public_key
    type: type.googleapis.com/google.protobuf.StringValue
title: Simple OpenShift 4.17 Cluster
```

This shows the parameters that must be provided when creating a cluster.

### Creating a cluster

To create a cluster, create a YAML manifest that includes the required template parameters. An example might look like this:

```bash
'@type': type.googleapis.com/fulfillment.v1.Cluster
spec:
  template: cloudkit.templates.ocp_4_17_small
  template_parameters:
    pull_secret:
      '@type': type.googleapis.com/google.protobuf.StringValue
      value: |
        {"auths":{...}}
    ssh_public_key:
      '@type': type.googleapis.com/google.protobuf.StringValue
      value: "..."
```

You can retrieve an appropriate pull secret from <https://console.redhat.com/openshift/downloads>. Scroll down to the "Tokens" section.

Assuming that the above content is in a file named `cluster.yaml`, you can create the cluster like this:

```bash
fulfillment-cli create -f cluster.yaml
```

Shortly after creating a cluster using the fulfillment service, you should see a ClusterOrder resource show up in the `innabox` namespace:

```bash
$ oc get clusterorder
NAME          TEMPLATE                            PHASE
order-gk6qn   cloudkit.templates.ocp_4_17_small   Progressing
```

This will spawn the `innabox-innabox-devel-create-hosted-cluster-workflow` job in AAP.

### List clusters

You can list clusters with the `get cluster` command:

```bash
$ fulfillment-cli get cluster
ID                                    TEMPLATE                           STATE        API URL  CONSOLE URL
d376f2b3-dd54-45ac-94c7-be7275d50f0b  cloudkit.templates.ocp_4_17_small  PROGRESSING  -        -
```

The `API URL` and `CONSOLE URL` fields will be filled out once the cluster is ready.

### Deleting a cluster

To delete a cluster, use the `delete cluster` command:

```bash
$ fulfillment-cli delete cluster d376f2b3-dd54-45ac-94c7-be7275d50f0b
```

!!! There is currently a bug with this where the clusters will not get fully cleaned up, so you have to run the following command

```
kubectl -n hardware-inventory label $(kubectl -n hardware-inventory get agents -o name) cloudkit.openshift.io/clusterorder-[clusterID]
```
## Troubleshooting

If things don't appear to be working, the first place to look will generally be the logs for the `innabox-innabox-devel-create-hosted-cluster` job. This is typical `ansible-playbook` output.

The logs for the `cloudkit-operator-controller-manager` pod may also be useful:

```bash
oc logs deploy/cloudkit-operator-controller-manager
```

Sometimes there are issues with the bare metal nodes. You can view the status of the nodes by looking at the Agent resources in the `hardware-inventory` namespace. If you place the following script in your `$PATH` as `kubectl-agents`:

```bash
#!/bin/bash

CLOUDKIT_AGENT_NAMESPACE="${CLOUDKIT_AGENT_NAMESPACE:-hardware-inventory}"

kubectl -n "$CLOUDKIT_AGENT_NAMESPACE" get agent \
  -o "custom-columns=\
ID:.metadata.name,\
HOSTNAME:.spec.hostname,\
APPROVED:.spec.approved,\
ROLE:.status.role,\
STAGE:.status.progress.currentStage,\
CLUSTERORDER:.metadata.labels['cloudkit\.openshift\.io/clusterorder'],\
CLUSTER:.spec.clusterDeploymentName.name,\
MACHINE:.metadata.labels.agentMachineRef,\
VALIDATED:.status.conditions[?(.type == 'Validated')].status,\
CONNECTED:.status.conditions[?(.type == 'Connected')].status" \
  "$@"
```

You can then run:

```bash
oc agents
```

Which will produce output like:

```
ID                                     HOSTNAME             APPROVED   ROLE          STAGE       CLUSTERORDER   CLUSTER       MACHINE                            VALIDATED   CONNECTED
25c41dfa-7da1-2ec1-62fe-589cff807b4b   moc-r4pac08u31-s1c   true       worker        Rebooting   order-gk6qn    order-gk6qn   nodepool-order-gk6qn-fc430-9ts7l   True        True
2f25a998-0f1d-c202-4fdd-a2c300c9b7da   moc-r4pac24u35-s1c   true       worker        Rebooting   order-gk6qn    order-gk6qn   nodepool-order-gk6qn-fc430-5r7sf   True        True
36c4906e-b96e-2de5-e4ec-534b45d61fa7   moc-r4pac08u31-s1b   true       auto-assign   <none>      <none>         <none>        <none>                             False       True
5180125a-614c-ac90-7adf-9222dc228704   moc-r4pac08u31-s1a   true       auto-assign   <none>      <none>         <none>        <none>                             True        True
d0743ac8-4c5f-7a5e-cae8-2bdda4baa12f   moc-r8pac23u26       false      auto-assign   <none>      <none>         <none>        <none>                             True        True
```

You should see the cluster name listed under both the `CLUSTERORDER` and `CLUSTER` columns, and you should find that both `CONNECTED` and `VALIDATED` are `True`.

### Expected failures

The `innabox-innabox-devel-create-hosted-cluster` will get triggered multiple times during a cluster install. You will sometimes see failed jobs in AAP for which the failure message looks like this:

```bash
TASK [Acquire lock] ************************************************************  10:59:53 AM
fatal: [localhost]: FAILED! => {"changed": false, "msg": "Failed to apply object: b'{\"kind\":\"Status\",\"apiVersion\":\"v1\",\"metadata\":{},\"status\":\"Failure\",\"message\":\"Apply failed with 2 conflicts: conflicts with \\\\\"order-gk6qn-17721-dmjfhypa\\\\\":\\\\n- .metadata.labels.cloudkit.openshift.io/aap-job-id\\\\n- .spec.holderIdentity\",\"reason\":\"Conflict\",\"details\":{\"causes\":[{\"reason\":\"FieldManagerConflict\",\"message\":\"conflict with \\\\\"order-gk6qn-17721-dmjfhypa\\\\\"\",\"field\":\".metadata.labels.cloudkit.openshift.io/aap-job-id\"},{\"reason\":\"FieldManagerConflict\",\"message\":\"conflict with \\\\\"order-gk6qn-17721-dmjfhypa\\\\\"\",\"field\":\".spec.holderIdentity\"}]},\"code\":409}\\n'", "reason": "Conflict"}
```

This is an expected error -- the job failed to acquire a lock because there was already an AAP job running for this cluster.