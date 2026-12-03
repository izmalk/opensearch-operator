# Documentation style — Charmed OpenSearch (opensearch-operator)

Scope walked: `README.md`, `docs/index.md`, the four Diátaxis landings, the tutorial (steps 1–2, 6), and a sample of how-to, explanation and reference pages (`manage-passwords`, `scale-horizontally`, `upgrade`, `back-up-and-restore/index`, `node-roles`, `cluster-health`, `security/index`, `alert-rules`, `system-requirements`, release-notes index). Not read in full: LDAP, OAuth, JWT, persistent-storage, load-testing, monitoring how-tos; tutorial steps 3–5 and 7; `contributing.md`; the nested `docs/dashboards/` docs set.

## 1. Voice & tone

- Neutral, professional, plain-technical. Not chatty; no humour.
- Task pages address the reader as an implicit "you" in imperative mood: "Remove **a single unit**", "Confirm the cluster is `active` and `idle`". Explicit "you" appears for capability statements ("you need to set the correct kernel parameters").
- Intro sentence of most sampled how-tos follows one template: "This guide shows how to …" (`manage-passwords.md`, `scale-horizontally.md`, `back-up-and-restore/index.md`).
- Tutorial pages switch to inclusive "we/let's": "let's take a look at the status of our charm", "We will do this in the next step" (`tutorial/6-scale-horizontally.md`, `tutorial/2-deploy-opensearch.md`).
- Explanation pages use declarative present tense and bold for defined terms: "assigned one or more **roles**" (`node-roles.md`).
- Product is named in full ("Charmed OpenSearch") in running prose; sentences are wrapped at about 120 characters in the source.

## 2. Audience assumptions

- Operator / platform engineer who already knows Juju basics (`juju integrate`, `juju status`, leader units) and Linux CLI. The tutorial states this directly: "some experience using a Linux-based CLI" and familiarity with "indices and users" (`tutorial/index.md`).
- Juju and OpenSearch jargon is mostly linked rather than defined (Juju, COS, Diátaxis, ISM, cluster allocation explain API). Charm-specific jargon (`init_hold`, main orchestrator, `peer-cluster`) is explained only in `explanation/node-roles.md`; how-tos use it without restating.
- Two parallel audiences are served in the same files: machine (LXD/VM) and Kubernetes operators, split with `tab-item` blocks (`how-to/deploy/standard.md`).

## 3. Formatting conventions

- MyST Markdown for Sphinx. Every page starts with `myst: html_meta: description:` front matter, then a `(label)=` anchor, then a single `#` title.
- Label convention: `<section>-<slug>` (`how-to-manage-passwords`, `explanation-node-roles`, `tutorial-6-scale-horizontally`). Not fully uniform — see section 5.
- How-to titles: "How to …" or verb-first in the nav ("Scale a cluster horizontally", "Enable LDAP authentication").
- Tutorial pages: numbered title ("6. Scale horizontally"), a breadcrumb blockquote ("> [Charmed OpenSearch Tutorial](tutorial-index) > 6. …"), and a closing "**Next step:**" note.
- Admonitions use MyST fences: ```` ```{note} ````, ```` ```{caution} ````, ```` ```{warning} ```` — used liberally for constraints (`scale-horizontally.md`, `back-up-and-restore/index.md`).
- Code blocks: ```` ```shell ```` for commands, ```` ```text ```` for sample output; full `juju status` output is pasted in tutorials. Collapsible `<details>` used for output examples in backups.
- Tables for enumerations (roles, health states, alert rules); `alert-rules.md` uses raw HTML `<table>` with shields.io badges, unlike every other page.
- How-to pages close with "## Next steps" or "## See also"; explanation pages with "## See also".
- Tutorial pages embed hidden `<!-- test:spread … -->` / `<!-- test:assert … -->` comments, so tutorial text is machine-tested.
- Landing pages end with a hidden `toctree` with `titlesonly`.

## 4. Completeness patterns

- Task pages nearly always show the exact command, then what to expect. Examples are present for actions (`juju run opensearch/leader get-password`, `set-password username=<username> password=<new-password>`).
- Failure modes are documented in-line: red/yellow health handling with a cause → resolution table (`scale-horizontally.md`), blocked statuses after invalid role removal (`node-roles.md`), "Missing requirements: vm.swappiness should be at most 0" (`tutorial/2-deploy-opensearch.md`).
- Safety warnings precede destructive steps ("Never remove multiple units in a single command").
- Parameters are explained in prose and notes rather than in a parameter table; there is no consolidated action/config reference in the repository (it is delegated to Charmhub, see `reference/index.md`).
- Kubernetes parity is partial: deployment and upgrade have K8s tabs, but many pages show only `opensearch` machine-charm commands.

## 5. Consistency & drift

**Terminology drift**
- "K8s" (216 occurrences) vs "Kubernetes" (77) used interchangeably; the charm is `opensearch-k8s`.
- "OpenSearch Operator" / "Charmed OpenSearch Operator" (README, release notes) vs "Charmed OpenSearch" (docs); README title is "OpenSearch Operator".
- "TLS certificates operator" (4) vs "TLS certificate operator" (1); "Self Signed Certificates" (3, prose) vs `self-signed-certificates` (111, charm name).
- "cluster manager" (prose) vs `cluster_manager` (role value) — both used, intentionally, but not always formatted consistently.
- "integration" (70) vs "relation" (41) — Juju renamed; `remove-relation` still appears in 9 places alongside `juju integrate`.
- "rollback" (48) vs "roll back" (7); "backup" vs "back up" (verb) is used correctly in most places.

**Style drift**
- `reference/alert-rules.md` is raw HTML with badge images; its `html_meta` description describes COS monitoring rather than alert rules.
- `reference/release-notes/revision-168.md` (Highlights / Requirements / Known issues) and `revision-315.md` (Features / Bug fixes / per-product) use different structures.
- Label prefixes are inconsistent: `how-to-guides-add-smtp-credentials`, `how-to-guides-enable-jwt-authentication`, `how-to-guides-upgrade-index` vs `how-to-manage-passwords`; `ref-alert-rules` vs `reference-system-requirements`; `dashboard-index`.
- `README.md` is a long installation and configuration walkthrough with its own kernel-setting instructions, in a different voice from the docs ("we'll do that by creating…").

**Conflicting or stale statements**
- `how-to/index.md` says the guides are "on machines", yet `how-to/deploy/standard.md` and `how-to/upgrade.md` cover Kubernetes too.
- `how-to/scale-horizontally.md` intro says it "shows how to remove nodes", but it also covers scale-up; its title and description say "adding or removing".
- `explanation/security/index.md` states the charm "currently run[s] on top of Ubuntu 22.04 LTS" while `reference/system-requirements.md` says "22.04 LTS (Jammy) or later" and `revision-315.md` and the tutorial output (`ubuntu@24.04`) show 24.04.
- `explanation/security/index.md` Authentication says the charm "supports the password authentication" only, while the how-to tree documents OAuth, JWT and LDAP.
- `reference/index.md` description promises "configuration options", but the page only links to Charmhub tabs.
- `explanation/index.md` front-matter description mentions "security, encryption, and authentication"; the page covers cluster architecture first.

**Strongest:** `docs/how-to/scale-horizontally.md` and `docs/explanation/cluster-health.md` — task steps, cause → action tables, cross-links between how-to and explanation, and explicit safety warnings.
**Weakest:** `docs/reference/` — only three pages; configuration, actions and integrations are not documented in-repo, and `alert-rules.md` breaks the formatting conventions.
