# Documentation structure — Charmed OpenSearch

Scope walked: docs root = `docs/` (excluding `_build`, `_dev`, `.venv`, the nested `docs/dashboards/` doc set) plus `README.md`, `CONTRIBUTING.md`, `SECURITY.md`; code root = `machine/` and `kubernetes/` (`config.yaml`, `actions.yaml`, `metadata.yaml`) cross-read at manifest level. Capability checks used file-level grep over 48 Markdown files; the charm Python (`src/charm.py` and the shared library) was not read function by function.

## 1. Documentation topology

- **Entry points:** `docs/index.md` (a "Get started … Contributing" table of links plus the Diátaxis explainer) and `README.md` (a long deploy walkthrough for both charms, then relations, TLS, security, contributing).
- **Diátaxis sections** (each with its own `index.md` and hidden toctree): `tutorial/` (7 numbered steps), `how-to/` (13 standalone pages and two subtrees: `deploy/`, `back-up-and-restore/`), `reference/` (3 pages + `release-notes/`), `explanation/` (6 pages + `security/` with 2 child pages).
- **Outside the four sections:** `contributing.md`; `dashboards/docs/…` linked from `docs/index.md` as "Dashboards documentation" in a separate toctree caption.
- **Navigation:** the home-page table groups pages by task theme (Deployment, Cluster management, Security, Internals) rather than by Diátaxis type, while `how-to/index.md` groups by a different set (Deployment, Security, Operations, Backup and restore, Upgrades, Monitoring). A new reader sees two overlapping categorisations.
- **Machine vs Kubernetes:** one doc set covers both charms; the split appears as tabs inside pages (`how-to/deploy/standard.md`) rather than in navigation.

## 2. Diátaxis coverage and balance

- **Tutorial:** complete and well-sequenced (set up → deploy → TLS → integrate → passwords → scale → clean up); machine/LXD only, with machine-tested steps. No Kubernetes tutorial path.
- **How-to:** the richest category — deploy, TLS, passwords, OAuth, JWT, LDAP, SMTP, scaling, integration, storage, performance, backup/restore, upgrade, monitoring, load testing. Some pages are very long and mix several tasks (`how-to/upgrade.md` is about 977 lines covering upgrade, rollback and recovery under one page; `how-to/deploy/standard.md` about 497 lines).
- **Reference:** thin. `reference/index.md` lists release notes, system requirements and default alert rules, and delegates actions, integrations and configuration options to Charmhub tabs.
- **Explanation:** solid on cluster internals (node roles, cluster health, profiles, persistent storage, TLS, cryptography, monitoring, software testing).
- **Misplaced or mixed pages:**
  - `explanation/software-testing.md` is listed in the Reference landing's description ("including release notes, system requirements, and software testing") but lives under explanation.
  - `how-to/monitoring.md` and `how-to/perform-load-testing.md` sit under "Monitoring" in the how-to index; load testing is a performance task.
  - `how-to/upgrade.md` mixes procedure and recovery narrative; `how-to/deploy/standard.md` carries environment prerequisites that belong partly in reference (`reference/system-requirements.md`).
  - `explanation/security/index.md` is partly a how-to-style checklist (OS, upgrades, encryption, authentication, monitoring).

## 3. Coverage gaps (code versus docs)

- [CODE↔DOCS GAP] Config option `plugin_opensearch_knn` (`machine/config.yaml:45`, `kubernetes/config.yaml:45`, default `true`, "Enable opensearch-knn") is not mentioned in any page under `docs/` or `README.md` — missing entirely.
- [CODE↔DOCS GAP] Action `status-detail` with parameter `recompute` (`machine/actions.yaml`, `kubernetes/actions.yaml`) is not mentioned in any page — missing entirely.
- [CODE↔DOCS GAP] Action `force-upgrade` ("Potential of *data loss* and *downtime*", `machine/actions.yaml:73`, same in `kubernetes/actions.yaml`) is not mentioned in `how-to/upgrade.md` or elsewhere, while its siblings `pre-upgrade-check`, `resume-upgrade` and `force-refresh-start` are documented there — missing entirely.
- [CODE↔DOCS GAP] The full set of charm configuration options in `config.yaml` (`init_hold`, `cluster_name`, `roles`, `roles_mapping`, `plugin_opensearch_knn`, `profile`, `ldap_user_base`, `ldap_user_search`, `ldap_user_rolename`, `ldap_role_name_attr`) has no in-repo reference page; each option is described only inside the task page that uses it, and `reference/index.md` defers to the Charmhub Configurations tab — raw reference only, scattered.
- [CODE↔DOCS GAP] The set of actions in `actions.yaml` (`set-tls-private-key`, `set-password`, `get-password`, `create-backup`, `list-backups`, `restore`, `pre-upgrade-check`, `resume-upgrade`, `force-upgrade`, `status-detail`, `force-refresh-start`) has no in-repo reference page; actions are documented only in task flows, with `reference/index.md` listing three as examples and linking to Charmhub — raw reference only, scattered.
- [CODE↔DOCS GAP] Config option `roles_mapping` (`machine/config.yaml`, "Mapping between IAM user ids and data-integrator created roles") appears only in `how-to/access-using-oauth.md` and is in no reference or other page — undiscoverable outside that how-to.
- [CODE↔DOCS GAP] Integration endpoints in `metadata.yaml` (for example `peer-cluster`, `peer-cluster-orchestrator`, `opensearch-client`, `certificates`, `s3-credentials`, `azure-credentials`, `gcs-credentials`, `oauth`, `jwt-configuration`, `smtp`, `ldap`, `ldap-certificate-transfer`, and `cos-agent` / `metrics-endpoint` / `grafana-dashboard` / `logging`) are documented per task but have no consolidated integrations reference page in the repository (`reference/index.md` links Charmhub) — raw reference only, scattered.

## 4. Structural gaps and risks

- No in-repo reference for charm configuration, actions or integrations, so users must leave the docs for Charmhub and cannot version-match them to the docs.
- `how-to/index.md` describes the guides as "on machines" although several cover Kubernetes; the home page and README do not tell a Kubernetes reader where to start.
- The tutorial is machine/LXD-only (`tutorial/1-set-up-the-environment.md`); there is no Kubernetes path and no pointer to a Kubernetes equivalent.
- `explanation/security/index.md` says authentication is password-only and the OS is Ubuntu 22.04, which contradicts the OAuth/JWT/LDAP how-tos and the 24.04 support in `reference/release-notes/revision-315.md`.
- Home-page table and section landings use different groupings; `docs/index.md` links "Alert rules" and "Release notes" under "Internals" though both are reference pages.
- Label prefixes are inconsistent (`how-to-guides-…`, `ref-…`, `reference-…`, `dashboard-index`), which makes cross-references fragile.
- `reference/release-notes/revision-168.md` and `revision-315.md` use different layouts, making release comparison harder.
- `docs/index.md` presents the machine and Kubernetes charms under one name; terminology drift between "K8s" and "Kubernetes" (see `doc-style.md`) compounds the lack of a Kubernetes path.
- The nested `docs/dashboards/` doc set and `docs/_build/` are untouched here; their coherence with the parent docs was not assessed.

## 5. Prioritized improvements

1. **[CODE↔DOCS GAP] Add an in-repo reference set** — `reference/configuration.md`, `reference/actions.md`, `reference/integrations.md` listing every option, action and endpoint from `config.yaml`, `actions.yaml` and `metadata.yaml`, linked from `reference/index.md`; ideally generated from those files to avoid drift.
2. **[CODE↔DOCS GAP] Document `force-upgrade` and `status-detail`** — add `force-upgrade` (with its data-loss warning) to `how-to/upgrade.md`, and a short how-to or reference entry for `status-detail` (statuses, `recompute`), cross-linked from `explanation/cluster-health.md`.
3. **[CODE↔DOCS GAP] Document `plugin_opensearch_knn`** — add what it enables, default, how and when to toggle it, in the new configuration reference and a mention in `how-to/deploy/standard.md`.
4. **Fix contradictory statements** — update `explanation/security/index.md` (authentication methods, supported Ubuntu base), `how-to/index.md` ("on machines"), and the `scale-horizontally.md` intro.
5. **[CODE↔DOCS GAP] Surface `roles_mapping` and the Kubernetes path** — link `roles_mapping` from the new configuration reference and the OAuth how-to in the how-to index, and add a Kubernetes entry point (a callout in `tutorial/index.md` or a short Kubernetes quickstart) so K8s readers are routed correctly.

## Limitations

Pages not read in full: `how-to/enable-ldap-authentication.md`, `access-using-oauth.md`, `enable-jwt-authentication.md`, `persistent-storage.md`, `monitoring.md`, `perform-load-testing.md`, `integrate-with-an-application.md`, `tls-encryption.md`, `add-smtp-credentials.md`, tutorial steps 3–5 and 7, `explanation/monitoring.md`, `explanation/performance-profiles.md`, `explanation/persistent-storage.md`, `contributing.md`, and the nested `docs/dashboards/` doc set. Capability coverage was checked by searching names across `docs/` Markdown; an option or action reported as undocumented was searched by exact name only. Charm Python code was not traced.
