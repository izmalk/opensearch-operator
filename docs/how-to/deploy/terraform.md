---
myst:
  html_meta:
    description: Deploy Charmed OpenSearch on machines or Kubernetes with Terraform and the Juju provider, including TLS, OpenSearch Dashboards, backups and COS.
---

(how-to-deploy-terraform)=

# How to deploy with Terraform

This guide shows how to deploy Charmed OpenSearch with [Terraform](https://developer.hashicorp.com/terraform) and the
[Juju Terraform provider](https://registry.terraform.io/providers/juju/juju/latest/docs) instead of the Juju CLI. It
covers both the **VM** charm (`opensearch`) and the **Kubernetes** charm (`opensearch-k8s`).

For a deployment with the Juju CLI, see [How to deploy Charmed OpenSearch](how-to-deploy-standard).

## Prerequisites

- A bootstrapped Juju controller and an existing model on the target cloud.
  [How to deploy Charmed OpenSearch](how-to-deploy-standard) covers preparing the substrate, bootstrapping a controller
  and creating a model.
- For the VM charm, a model with the kernel parameters that OpenSearch requires. See
  [Kernel parameter configuration](how-to-deploy-kernel-parameters) in the same guide.
- The Juju CLI, logged in to the controller. With the provider block used below, Terraform connects to the controller
  that the Juju CLI is currently using.
- Terraform `1.11` or later.

Check your hardware against the [system requirements](reference-system-requirements).

## Write the Terraform configuration

Create an empty directory and add a `main.tf` file. It looks up your model and deploys OpenSearch with the product
module for your substrate:

`````{tab-set}
---
sync-group: substrate
---
````{tab-item} VM
:sync: vm

```hcl
terraform {
  required_providers {
    juju = {
      source  = "juju/juju"
      version = ">= 2.2.1"
    }
  }
}

provider "juju" {}

variable "model_name" {
  description = "Name of the existing Juju model to deploy to"
  type        = string
}

data "juju_model" "opensearch" {
  name  = var.model_name
  owner = "admin"
}

module "opensearch" {
  source = "git::https://github.com/canonical/opensearch-operator//terraform/machine/product/simple_deployment?ref=2/edge"

  opensearch = {
    model_uuid = data.juju_model.opensearch.uuid
  }
}
```
````

````{tab-item} K8s
:sync: k8s

```hcl
terraform {
  required_providers {
    juju = {
      source  = "juju/juju"
      version = ">= 2.2.1"
    }
  }
}

provider "juju" {}

variable "model_name" {
  description = "Name of the existing Juju model to deploy to"
  type        = string
}

data "juju_model" "opensearch" {
  name  = var.model_name
  owner = "admin"
}

module "opensearch" {
  source = "git::https://github.com/canonical/opensearch-operator//terraform/kubernetes/product/simple_deployment?ref=2/edge"

  opensearch = {
    model_uuid = data.juju_model.opensearch.uuid
  }
}
```

The module sets the `trust` option on the OpenSearch application, so you do not need an equivalent of the `--trust`
flag.
````

`````

Replace `admin` with the owner of your model if it is a different user. To pin the module to a fixed version, replace
`2/edge` in the `source` URL with a commit hash.

Then add an `opensearch.auto.tfvars` file next to it, with the name of your model:

```hcl
model_name = "<model-name>"
```

Terraform loads `.auto.tfvars` files from the working directory automatically.

With only the `opensearch` argument set, the module deploys:

- a three-unit OpenSearch application from the `2/edge` channel on Ubuntu 24.04 LTS, named `opensearch` for the VM charm
  and `opensearch-k8s` for the Kubernetes charm;
- the `self-signed-certificates` application, integrated with OpenSearch to provide TLS.

To change the application name, number of units, channel, constraints or charm configuration, set `app_name`, `units`,
`channel`, `constraints` or `config` in the `opensearch` argument. For example, to use the `production`
[profile](how-to-optimize-cluster-performance):

```hcl
  opensearch = {
    model_uuid = data.juju_model.opensearch.uuid
    config     = { profile = "production" }
  }
```

## Deploy

Initialise the working directory. Terraform downloads the Juju provider from the Terraform Registry and the module
together with two modules that it includes from GitHub:

```shell
terraform init
```

The command ends with:

```text
Terraform has been successfully initialized!
```

Check the configuration and preview the changes:

```shell
terraform validate
terraform plan
```

The plan adds five resources: the OpenSearch application, the `self-signed-certificates` application, the integration
between them, and two helper resources that record when the deployment was created and updated. It ends with:

```text
Plan: 5 to add, 0 to change, 0 to destroy.
```

Apply the plan and enter `yes` when Terraform asks for confirmation:

```shell
terraform apply
```

Terraform waits until the applications are created. On success, it prints:

```text
Apply complete! Resources: 5 added, 0 changed, 0 destroyed.
```

Watch the units start in the model:

```shell
juju status --model <model-name> --watch 1s
```

The deployment is ready when every unit shows `active` and `idle`. The module integrates a TLS provider as part of the
deployment, so no separate TLS step is needed, unlike after a plain `juju deploy`. The revisions and addresses in your
output differ from the example:

`````{tab-set}
---
sync-group: substrate
---
````{tab-item} VM
:sync: vm

```text
App                       Version  Status  Scale  Charm                     Channel   Rev  Exposed  Message
opensearch                         active      3  opensearch                2/edge    435  no
self-signed-certificates           active      1  self-signed-certificates  1/stable  727  no

Unit                         Workload  Agent  Machine  Public address  Ports     Message
opensearch/0*                active    idle   1        10.193.114.99   9200/tcp
opensearch/1                 active    idle   2        10.193.114.3    9200/tcp
opensearch/2                 active    idle   3        10.193.114.139  9200/tcp
self-signed-certificates/0*  active    idle   0        10.193.114.145
```
````

````{tab-item} K8s
:sync: k8s

```text
App                       Version  Status  Scale  Charm                     Channel   Rev  Address         Exposed  Message
opensearch-k8s                     active      3  opensearch-k8s            2/edge     85  10.152.183.249  no
self-signed-certificates           active      1  self-signed-certificates  1/stable  727  10.152.183.199  no

Unit                         Workload  Agent  Address     Ports  Message
opensearch-k8s/0             active    idle   10.1.0.228
opensearch-k8s/1*            active    idle   10.1.0.118
opensearch-k8s/2             active    idle   10.1.0.50
self-signed-certificates/0*  active    idle   10.1.0.35
```
````

`````

```{note}
When you later change the module arguments, the plan replaces the helper resource that records the update time, so
`terraform apply` reports one resource as destroyed. No application is removed.
```

## (Optional) Add OpenSearch Dashboards

To deploy OpenSearch Dashboards in the same model, add the `opensearch_dashboards` argument to the module block:

`````{tab-set}
---
sync-group: substrate
---
````{tab-item} VM
:sync: vm

```hcl
  opensearch_dashboards = {}
```
````

````{tab-item} K8s
:sync: k8s

On Kubernetes, Dashboards is reached through an ingress, so the module also needs an ingress provider that is deployed
in the same model, such as `traefik-k8s`:

```shell
juju deploy traefik-k8s --channel latest/stable --trust --model <model-name>
```

Then pass its `ingress` endpoint to the module:

```hcl
  opensearch_dashboards = {}
  ingress_integration   = { kind = "endpoint", name = "traefik-k8s", endpoint = "ingress" }
```

Without `ingress_integration`, `terraform validate` passes, but `terraform plan` fails with
`ingress_integration` is unset. OpenSearch Dashboards requires an ingress provider.

After `terraform apply`, ask Traefik for the address of Dashboards:

```shell
juju run --model <model-name> traefik-k8s/0 show-proxied-endpoints
```

Open the URL listed for `opensearch-dashboards-k8s` in a browser. It has the form
`http://<load-balancer-address>/<model-name>-opensearch-dashboards-k8s`.
````

`````

Set `tls = true` in `opensearch_dashboards` to give Dashboards its own certificate from the TLS provider, so that it
serves `https`.

On Kubernetes, Traefik then connects to Dashboards over `https` and must trust the CA that signed the Dashboards
certificate. Until it does, the Dashboards URL returns HTTP status `500`. Integrate Traefik with the CA of the TLS
provider, for example with the default provider:

```shell
juju integrate --model <model-name> traefik-k8s:receive-ca-cert self-signed-certificates:send-ca-cert
```

## (Optional) Use your own TLS provider

By default, the module deploys `self-signed-certificates`. Self-signed certificates are not recommended for production
clusters. To use another provider, set `certificates_integration` in the module block. The module then does not deploy
`self-signed-certificates`.

To use a provider offered from another model, pass the offer URL:

```hcl
  certificates_integration = { kind = "offer", url = "admin/pki.vault" }
```

```{note}
Create the offer before you run `terraform apply`. The plan does not check that the offer exists. If it does not,
`terraform apply` deploys the OpenSearch application and then fails with
`Unable to consume remote offer, got error: application offer ... not found`. The application stays in the model
without TLS until you create the offer and run `terraform apply` again.
```

To use a provider application that is deployed in the same model, set `kind = "endpoint"` and pass the application name
and its certificates endpoint:

```hcl
  certificates_integration = { kind = "endpoint", name = "<application-name>", endpoint = "<endpoint-name>" }
```

For more on certificates, see [How to manage TLS encryption](how-to-enable-tls-encryption).

## (Optional) Configure backups

The module can deploy a storage integrator for backups. Set `backups` to the storage type, which is one of `s3`,
`azure-storage` or `gcs`, and to the settings of the integrator. For example, for S3:

```hcl
  backups = {
    storage_type = "s3"
    config       = { bucket = "my-bucket", path = "opensearch", region = "eu-central-1" }
  }

  s3_access_key     = var.s3_access_key
  s3_secret_key     = var.s3_secret_key
  s3_secret_version = 1
```

Declare the credentials in `main.tf` as sensitive, ephemeral variables:

```hcl
variable "s3_access_key" {
  type      = string
  sensitive = true
  ephemeral = true
}

variable "s3_secret_key" {
  type      = string
  sensitive = true
  ephemeral = true
}
```

Supply the credentials through environment variables when you run both `terraform plan` and `terraform apply`:

```shell
export TF_VAR_s3_access_key="<access-key>"
export TF_VAR_s3_secret_key="<secret-key>"
```

The module stores the credentials in a Juju secret through a write-only attribute, so they are not saved in the
Terraform state. The `s3_secret_version` variable controls that secret: `1` creates it, a higher number rotates it, and
`0` removes it. A new revision of the secret is created only when the credentials have changed, so increment the version
together with the new credentials.

```{note}
If the bucket does not exist, the charm tries to create it, so the credentials need permission to create buckets.

OpenSearch sends virtual-hosted requests to the S3 store, addressed to `<bucket>.<endpoint-host>`. Amazon S3 serves them
without any setup. For another S3-compatible store, set `endpoint` in `config`. The store must accept requests for that
host name, and the name must resolve from the OpenSearch units. Otherwise, backups fail, for example with
`403 Access Denied` or `UnknownHostException`.
```

For Azure Storage, use `azure_storage_secret_key` and `azure_storage_secret_version`. For Google Cloud Storage, use
`gcs_secret_key` and `gcs_secret_version`. To use a Juju secret that you created yourself, set `s3_secret_uri`,
`azure_storage_secret_uri` or `gcs_secret_uri` instead, and leave the version at `0`.

To use a storage integrator that you deployed yourself, set `backups_integration` instead of `backups`:

```hcl
  backups_integration = { storage_type = "s3", kind = "offer", url = "admin/storage.s3-integrator" }
```

Setting both `backups` and `backups_integration` is not allowed. Configure the credentials on your own integrator and
remove the credential arguments, such as `s3_secret_version`, from the module block. Otherwise, `terraform plan` fails
with `` `s3_secret_version` can't be used with `backups_integration`. `` After deployment, see
[Create a backup](how-to-create-a-backup).

## (Optional) Enable monitoring with COS

The module does not deploy the Canonical Observability Stack (COS). Deploy `grafana-agent` in the same model, integrate
it with COS, and pass its endpoints to the module. OpenSearch and Dashboards then send metrics, logs and dashboards
through the agent.

`````{tab-set}
---
sync-group: substrate
---
````{tab-item} VM
:sync: vm

Deploy `grafana-agent` in the model:

```shell
juju deploy grafana-agent --model <model-name>
```

Then pass its `cos-agent` endpoint to the module:

```hcl
  cos_agent_integration = { name = "grafana-agent", endpoint = "cos-agent" }
```
````

````{tab-item} K8s
:sync: k8s

Deploy `grafana-agent-k8s` in the model:

```shell
juju deploy grafana-agent-k8s --trust --model <model-name>
```

Then pass its endpoints to the module:

```hcl
  metrics_endpoint_integration  = { kind = "endpoint", name = "grafana-agent-k8s", endpoint = "metrics-endpoint" }
  logging_integration           = { kind = "endpoint", name = "grafana-agent-k8s", endpoint = "logging-provider" }
  grafana_dashboard_integration = { kind = "endpoint", name = "grafana-agent-k8s", endpoint = "grafana-dashboards-consumer" }
```
The module creates six integrations: OpenSearch and Dashboards each send metrics, logs and dashboards through the agent.
In Grafana, the dashboards appear as **Charmed OpenSearch** and **Charmed Opensearch Dashboards**.
````

`````

For the COS side of the setup, see [How to enable monitoring](how-to-monitoring).

## Remove the deployment

To remove everything that the module deployed, run:

```shell
terraform destroy
```

Enter `yes` when Terraform asks for confirmation. Terraform removes the applications, the integrations and the secrets
that it created, and waits until Juju has removed them. On success, it prints:

```text
Destroy complete! Resources: 14 destroyed.
```

The number of resources depends on the substrate and on the optional sections that you added. The model stays, together
with applications that you deployed with the Juju CLI instead of Terraform, such as a telemetry collector, an ingress
provider or your own TLS provider. To remove those as well, use `juju remove-application`.

If you passed offer URLs to the module, the remote applications for those offers also stay in the model. Remove them
with `juju remove-saas <application-name> --model <model-name>`. While a remote application named
`self-signed-certificates` is in the model, a new deployment with the default TLS provider fails with
`saas application with same name already exists`.

```{warning}
Removing the deployment deletes all data stored in the cluster. Create a backup first, see
[Create a backup](how-to-create-a-backup).
```

## Deploy a large cluster

The `simple_deployment` module deploys one OpenSearch application. To deploy a cluster of several applications with
dedicated node roles, use the `large_deployment` module of your substrate. It takes `main.model_uuid` instead of
`opensearch.model_uuid`, and its inputs are listed in the module README:

- [VM large deployment module](https://github.com/canonical/opensearch-operator/tree/2/edge/terraform/machine/product/large_deployment)
- [Kubernetes large deployment module](https://github.com/canonical/opensearch-operator/tree/2/edge/terraform/kubernetes/product/large_deployment)

For the node roles and orchestrators that such a cluster uses, see
[How to launch a large deployment](how-to-deploy-large).

## Next steps

The full list of inputs and outputs of each module is in its README:

- [VM module](https://github.com/canonical/opensearch-operator/tree/2/edge/terraform/machine/product/simple_deployment)
- [Kubernetes module](https://github.com/canonical/opensearch-operator/tree/2/edge/terraform/kubernetes/product/simple_deployment)

Then continue with:

- [Integrate with an application](how-to-integrate-with-an-application)
- [Scale horizontally](how-to-scale-horizontally)
- [Enable monitoring](how-to-monitoring)
