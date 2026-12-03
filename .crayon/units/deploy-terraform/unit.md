---
title: "How to deploy with Terraform"
intent: "how-to"
audience: "Operators with minimal Terraform and Juju experience who deploy Charmed OpenSearch declaratively instead of with the Juju CLI"
targets:
  - "how-to/deploy/terraform.md"
sources:
  - "terraform/machine/product/simple_deployment/README.md"
  - "terraform/machine/product/simple_deployment/variables.tf"
  - "terraform/machine/product/simple_deployment/terraform.tf"
  - "terraform/kubernetes/product/simple_deployment/README.md"
  - "terraform/kubernetes/product/simple_deployment/variables.tf"
  - "terraform/machine/product/large_deployment/README.md"
  - "terraform/kubernetes/product/large_deployment/README.md"
notes: "Structure modelled on the Charmed Apache Kafka Terraform how-to. Use the module READMEs and variables.tf as the source of truth; do not copy Kafka-specific variables. Terraform >= 1.11 and Juju provider >= 2.2.1 come from terraform.tf. Add the page to the toctree in how-to/deploy/index.md. Follow glossary.md wording."
---
## Intent & scope

A task guide for operators with minimal Terraform and Juju experience who want to deploy Charmed OpenSearch declaratively with Terraform and the Juju provider instead of the Juju CLI. It covers machine and Kubernetes models side by side, and the single-application cluster. It points to the large-deployment module for multi-application clusters. It is not a full reference for module inputs and outputs; those stay with the module READMEs.

## Outline / acceptance

- Start state: the reader has a bootstrapped Juju controller, an existing model and Terraform installed, and can tell which module matches their model (machine or Kubernetes).
- End state: a running three-unit cluster that reports `active` and `idle` in `juju status`, with TLS provided by default through a self-signed certificate provider.
- Optional extras, each in its own section: OpenSearch Dashboards (with ingress on Kubernetes), an external TLS provider, backups to S3, Azure or Google Cloud storage, and COS monitoring.
- The reader knows how to supply credentials so that they are not stored in Terraform state.
- The reader is pointed to the module READMEs for the full list of inputs and outputs, to the large-deployment module for multi-application clusters, and to the Juju CLI deployment guide.
