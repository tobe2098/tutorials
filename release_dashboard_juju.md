# Deploying the release dashboard on MicroK8s with Juju

This tutorial deploys the release dashboard (GitHub issue and PR statistics) on a Kubernetes cloud, managed by Juju, and exposes the web page over HTTPS behind a password.

The dashboard has two services, each packaged as a rock (OCI image) and a charm:

| Service | Does | Talks to |
| --- | --- | --- |
| `collector` (`release-collector`) | Polls GitHub on a schedule or on request, stores issue and PR counts | GitHub (egress), PostgreSQL |
| `web` (`release-web`) | Shows the stored numbers, has a "Sync now" button | The collector's internal API only |

Only the collector touches the database and only the web service is exposed. The collector gets no ingress at all.

---

## 1. Prerequisites

**Cluster and tooling (on the build machine):**

- A Kubernetes cloud known to Juju, for example MicroK8s with the `registry` addon enabled (`microk8s enable registry`, which serves a registry at `localhost:32000`).
- A Juju controller bootstrapped on that cloud.
- `rockcraft`, `charmcraft`, `skopeo` (bundled as `rockcraft.skopeo`) and the `juju` client.

**Credentials and network:**

- A read-only GitHub token with access to the repositories you want to track. Never commit it.
- Egress from the collector to `api.github.com`. If you run behind a proxy allowlist, check that the model's proxy reaches the workload.
- A DNS name pointing at the Traefik address, and a DNS provider that lego supports for certificates (this tutorial uses DuckDNS).

---

## 2. Build and push the images

Pack both rocks and charms from the repository root:

```bash
(cd collector && rockcraft pack && cd charm && charmcraft pack)
(cd web && rockcraft pack && cd charm && charmcraft pack)
```

Push the rocks into the cluster registry. Replace `<registry>` with `localhost` for MicroK8s, or with the host name of your registry:

```bash
rockcraft.skopeo --insecure-policy copy --dest-tls-verify=false \
  oci-archive:collector/release-collector_*.rock docker://<registry>:32000/release-collector:0.1

rockcraft.skopeo --insecure-policy copy --dest-tls-verify=false \
  oci-archive:web/release-web_*.rock docker://<registry>:32000/release-web:0.1
```

---

## 3. Deploy the applications

Create a model and deploy PostgreSQL, the collector and the web app:

```bash
juju add-model review-dashboard

juju deploy postgresql-k8s --channel 16/stable --trust

juju deploy ./collector/charm/release-collector_*.charm release-collector \
  --resource app-image=<registry>:32000/release-collector:0.1 \
  --config repos=canonical/multipass

juju deploy ./web/charm/release-web_*.charm release-web \
  --resource app-image=<registry>:32000/release-web:0.1

juju integrate release-collector postgresql-k8s
```

`repos` is a comma-separated list of `owner/repo` values. The collector creates its database through the PostgreSQL integration, so nothing else is needed for storage.

---

## 4. Secrets and configuration

Store secrets in Juju rather than in config values. Each secret is created, then granted to the application that reads it.

### GitHub token

```bash
juju add-secret gh-token value=<GITHUB_TOKEN>
juju grant-secret gh-token release-collector
juju config release-collector github-token=secret:<gh-token-id>
```

`<gh-token-id>` is the ID printed by `juju add-secret`. You can list IDs with `juju secrets`.

### Team members (optional)

`team-members` limits the LOC table to specific GitHub logins. Without it, everyone is listed.

```bash
juju config release-collector team-members=login1,login2
```

### Web password

```bash
juju add-secret web-password value=<PASSWORD>
juju grant-secret web-password release-web
juju config release-web password=secret:<web-password-id>
```

With the option set, the page asks for the password. The session cookie is valid for 7 days, and a client gets 5 failed attempts per 15 minutes. `/healthz` stays open. Without the option, the page is open to anyone who can reach it, so always set it.

### Staging page (optional)

The staging page at `/staging` shows LOC and scores, which the production page hides. It has its own password:

```bash
juju add-secret web-staging-password value=<STAGING_PASSWORD>
juju grant-secret web-staging-password release-web
juju config release-web staging-password=secret:<web-staging-password-id>
```

### Optional collector tuning

```bash
juju config release-collector review-team=canonical/multipass handover-hours=0.5
```

Other options and their defaults are listed in section 8.

---

## 5. Ingress and HTTPS

Traefik routes traffic to the web app, and lego obtains the certificate:

```bash
juju deploy traefik-k8s --trust
juju integrate release-web traefik-k8s

juju deploy lego          # or your own CA charm
juju integrate traefik-k8s:certificates lego:certificates
```

For DuckDNS, the lego charm needs the token as a Juju secret with the key `token`. Create it and grant it to the lego application:

```bash
juju add-secret duckdns-token token=<DUCKDNS_TOKEN>
juju grant-secret duckdns-token lego
```

Then point lego's configuration at that secret (`juju config lego ...`, see the lego charm's documentation for the exact option name).

Point your DNS name at the Traefik address (`juju status traefik-k8s` shows it).

The collector gets no ingress. Its internal API is for the web app only and has no authentication, so it must never be exposed.

> **Staging certificates:** if lego first obtained a certificate from a staging CA, switch to the production server and recreate the `traefik-k8s:certificates` relation:
>
> ```bash
> juju remove-relation traefik-k8s:certificates lego:certificates
> juju integrate traefik-k8s:certificates lego:certificates
> ```

---

## 6. Verify

Check that every unit is active and the relations exist:

```bash
juju status --relations
curl -I https://<your-host>/healthz
```

Open `https://<your-host>` in a browser, log in and press **Sync now**. If the page shows no data, read the collector's log:

```bash
juju debug-log --include release-collector
```

Common causes: the GitHub token is missing or lacks access to the repository, the egress proxy blocks `api.github.com`, or the database relation is not integrated.

---

## 7. Update later

Rebuild and redeploy the changed part with the repository's script:

```bash
./redeploy.sh collector            # rock changes only
./redeploy.sh web --charm          # rock and charm changes
./redeploy.sh all --charm
```

`--charm` is needed when `charmcraft.yaml` or `charm.py` changed. The script pushes each rock under a fresh timestamp tag, because nodes never re-pull a tag they already have and Juju ignores a resource that has not changed. Set `PUSH_REGISTRY` and `PULL_REGISTRY` if the registry host name differs between the build and the cluster.

If a token was ever pasted into a file, a log or a chat, revoke it on GitHub, create a new one, and update the `gh-token` secret:

```bash
juju update-secret gh-token value=<NEW_GITHUB_TOKEN>
```

---

## 8. Collector options reference

Set these with `juju config release-collector <option>=<value>`.

| Option | Default | Meaning |
| --- | --- | --- |
| `repos` | | Comma-separated `owner/repo` |
| `github-token` | | Secret with key `value` |
| `github-api-url` | `https://api.github.com` | Change only for GitHub Enterprise |
| `poll-interval` | `1800` | Seconds between scheduled polls |
| `cache-ttl` | `900` | Seconds a cached GitHub response is reused without a request |
| `merged-days` | `30` | Window for "PRs merged" |
| `team-members` | everyone | Logins listed in the LOC table |
| `history-days` | `182` | Closed issues and PRs kept for lifespan statistics |
| `sync-min-interval` | `600` | Minimum seconds between two "Sync now" runs |
| `sync-daily-limit` | `12` | "Sync now" runs per rolling 24 h. Extra requests are queued (at most one) |
| `review-team` | | Team slug used for primary-reviewer detection |
| `handover-hours` | | Window in hours for the primary reviewer hand-over |

The web app has `password`, `staging-password` and `collector-url` (default `http://release-collector:8080`).

---

## 9. Quick troubleshooting

| Symptom | Check |
| --- | --- |
| `Sync now` does nothing | `juju debug-log --include release-collector`; the daily limit may be reached |
| Empty tables | GitHub token scope and the `repos` value |
| Login loops | The `password` secret is granted to `release-web` |
| Certificate not issued | DuckDNS token secret and DNS record; for staging certificates, see section 5 |
| Collector cannot reach GitHub | Proxy allowlist for `api.github.com` |
