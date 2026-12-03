# Glossary — Charmed OpenSearch

Terms are taken from how the documentation prose uses them. Sampled, not exhaustive: pages not read in full are listed in `doc-style.md` (LDAP, OAuth, JWT, persistent-storage, load-testing, monitoring how-tos; tutorial steps 3–5, 7).

| Term | Definition | Aliases | Notes |
|------|------------|---------|-------|
| Admin user | The internal `admin` charm user used for cluster administration only; client applications get their own credentials through an integration. | `admin` | Other internal users: `kibanaserver`, `monitor` (`manage-passwords.md`). |
| Application (Juju) | The Juju-level grouping of units of one charm; in Charmed OpenSearch all units of one application share the same roles. | Juju application | Large deployments combine several applications into one OpenSearch cluster. |
| Backup | A snapshot of cluster data written to object storage (S3, Azure, GCS); excludes the security configuration. | snapshot, back up (verb) | "backup" (86) vs "back up" (11) used as noun/verb; docs mix "backup" and "snapshot" for the same thing. |
| Charmed OpenSearch | The Canonical-distributed OpenSearch operator charm(s) and the documentation product name. | Charmed OpenSearch Operator, OpenSearch Operator | inconsistent — README title is "OpenSearch Operator"; docs use "Charmed OpenSearch". |
| Charmed OpenSearch Dashboards | The separate charm providing OpenSearch Dashboards, documented in a sibling doc set. | OpenSearch Dashboards, Dashboards | The internal user `kibanaserver` is used by it (`manage-passwords.md`). |
| Cluster health | The `green` / `yellow` / `red` state of shard allocation, reflected in the Juju application status. | health status | `yellow` splits into temporary and permanent (`cluster-health.md`). |
| Cluster manager | The elected node that handles cluster-wide operations; one is elected among `cluster_manager`-eligible nodes. | cluster_manager (role value) | "cluster manager" in prose and `cluster_manager` as the role value; OpenSearch API output in `upgrade.md` still shows `discovered_master`. |
| `cluster_name` | Config option naming the OpenSearch cluster; all applications of a large deployment must share it. | — | Set once per deployment (`config.yaml`). |
| Coordinating | Node role that routes requests and aggregates results without holding data. | `coordinating` | — |
| COS | Canonical Observability Stack, the Grafana/Prometheus/Loki/Alertmanager monitoring stack the charm integrates with. | Canonical Observability Stack, COS Lite | "COS" (92) used much more than the spelled-out name (5). |
| Data integrator | Charm that provides credentials and connection details to non-Juju applications via the `opensearch_client` interface. | data-integrator | Hyphenated charm name (90) vs "Data Integrator" prose (9). |
| Data tier | Temperature classification of data nodes — `hot`, `warm`, `cold`, `frozen`, `content` — set as `data.<temperature>`. | temperature | A charm convenience: the charm sets `node.attr.temp`; it does not move data (`node-roles.md`). |
| Failover orchestrator | Recommended dedicated `cluster_manager` application that takes over orchestration if the main orchestrator fails; needs `init_hold=true`. | — | Mentioned once by this exact name. |
| `init_hold` | Config option that keeps an application from starting until it is integrated with the main orchestrator. | — | Must be `true` on every application except the main orchestrator. |
| Integration | A Juju link between two charms, created with `juju integrate`. | relation, relate | inconsistent — "integration" (70) vs "relation" (41); `remove-relation` still shown in 9 places. |
| Juju | The orchestration engine used to deploy and operate the charm; docs call it an operator lifecycle manager. | OLM | — |
| Kubernetes charm | The `opensearch-k8s` charm that runs OpenSearch as a container workload. | K8s charm, `opensearch-k8s` | inconsistent — "K8s" (216) vs "Kubernetes" (77). |
| Large deployment | One OpenSearch cluster composed of several Juju applications with different roles, built around a main orchestrator. | large-scale deployment | "Large scale deployments" in revision-168 notes. |
| Leader unit | The Juju unit that receives action calls such as `get-password` and `set-password` (`opensearch/leader`). | leader | — |
| Machine charm | The `opensearch` charm that installs OpenSearch from a snap on VMs or LXD machines. | VM charm, machine-based charm | "VM charm" in `system-requirements.md`. |
| Main orchestrator | The application that bootstraps the cluster and distributes the cluster UUID, admin certificates and shared config; `init_hold=false`. | — | External integrations (SMTP, JWT, OAuth) must target it. |
| Node roles | Roles assigned per application via the `roles` option: `cluster_manager`, `data`, `data.<temperature>`, `ingest`, `coordinating`, `voting_only`, `ml`. | roles | Empty value auto-assigns `data, ingest, ml, cluster_manager`. |
| Peer cluster | The relation family (`peer-cluster`, `peer-cluster-orchestrator`) used to join applications into one cluster. | peer-cluster relation | — |
| Performance profile | The `profile` option (`production` or `testing`) that tunes JVM heap and resource use. | profile | The tutorial recommends `testing` on LXD. |
| Pre-upgrade check | The `pre-upgrade-check` action run before a minor upgrade. | — | Also lists `resume-upgrade` and `force-refresh-start` in `how-to/upgrade.md`. |
| Self-signed certificates | The TLS certificates provider charm used in the tutorial and examples; not recommended for production. | Self Signed Certificates Operator, `self-signed-certificates` | Charm name (111) vs prose capitalisation (3). |
| TLS certificates provider | Any charm implementing the `tls-certificates` interface that issues certificates for HTTP and transport layers; TLS is mandatory for the charm to start. | TLS certificates operator, TLS certificate operator | inconsistent — "certificates"/"certificate" operator; "operator" vs "provider". |
| Unit | A single Juju unit (one node) of an application; the unit of scaling. | node, Juju unit | "node" and "unit" are used interchangeably in scaling pages. |
| `voting_only` | Role that takes part in cluster-manager election but is never eligible to become cluster manager. | — | — |
