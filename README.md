# cert-manager (controller)

Wraps the [Jetstack cert-manager Helm chart](https://github.com/cert-manager/cert-manager/tree/master/deploy/charts/cert-manager). Deploys the cert-manager controller and, by default, installs the CRDs as part of the release.

## Credits

| Project | Use |
|--------|-----|
| [cert-manager (Jetstack)](https://github.com/cert-manager/cert-manager) | Certificate management controller and Helm chart |

**Deploy this chart before the `certificates` chart** so the controller and CRDs exist before any Certificate or ClusterIssuer resources are applied.

## Features

- **Controller** — Issues and renews certificates based on Certificate and ClusterIssuer resources.
- **CRDs** — `crds.enabled: true` installs cert-manager CRDs via the chart (optional; can install CRDs separately with kubectl for upgrade safety).
- **DNS-01** — Recursive nameservers and propagation checks are configurable (e.g. for DigitalOcean or private DNS).

## Configuration

Key values in `values.yaml` under `certmanager`:

| Area | What to set |
|------|-------------|
| **CRDs** | `crds.enabled` — `true` to install CRDs with Helm; set `false` if you install CRDs separately. |
| **DNS-01** | `dns01RecursiveNameservers`, `dns01RecursiveNameserversOnly` — for DNS challenge propagation. |
| **Webhook** | `webhook.securePort`, `webhook.hostNetwork` — adjust if needed for your cluster (e.g. hostNetwork for certain CNIs). |

Run `helm dependency update` in this directory after changing `Chart.yaml` or versions.

## Upgrading (1.16 → 1.19+)

- **CRDs:** No change to Certificate or ClusterIssuer schema; our `cert-manager.io/v1` resources are unchanged. From 1.18, defaults for `Certificate.spec.privateKey.rotationPolicy` (Always) and `revisionHistoryLimit` (1) apply if unset; no values changes required.
- **1.17:** RSA 3072/4096 certs use SHA-384/SHA-512; we use ECDSA only. ValidateCAA feature gate deprecated (remove if set).
- **1.19:** Use 1.19.2+ (1.19.0 had re-issuance bug). Run `helm dependency update` in this directory after bumping the version in `Chart.yaml`. `Chart.lock` and `charts/` are gitignored (not committed); run locally before install/upgrade. If the Jetstack HTTP repo does not yet list 1.19.3, you can switch the dependency to OCI: `repository: oci://quay.io/jetstack/charts/cert-manager` (Helm 3.8+).

## Argo CD

Deploy as an Argo CD Application (Helm, from this repo). Sync the **cert-manager** application before the **certificates** application. Upgrades: bump the cert-manager dependency version in `Chart.yaml`, run `helm dependency update`, commit, then sync.
