# platform-api

Crossplane configuration package with self-service APIs for a Kubernetes platform: customers and their services,
isolated namespaces, Postgres databases and Azure app environments. Published as `ghcr.io/tim275/platform-api`
and installed by [talos-homelab](https://github.com/Tim275/talos-homelab).

```
crossplane.yaml           package metadata, required functions and providers
apis/customer/            Customer: services list, creates one instance per service
apis/customernamespace/   namespace per instance: Pod Security restricted, quota, limits, default-deny network
apis/n8ninstance/         n8n with its own namespace, database and encryption key
apis/postgresdatabase/    role, database and credentials in the central Postgres
apis/appenvironment/      Azure: VNet, subnet, storage account and Key Vault reachable only from the subnet, Entra ID app with read access
examples/                 one example per API, rendered in CI
tests/functions.yaml      function versions for rendering, kept current by Renovate
VERSION                   major.minor, the patch number counts releases
```

The cluster side lives in talos-homelab under `kubernetes/platform/automation/crossplane`: Crossplane, functions,
providers, RBAC for the compositions and one `EnvironmentConfig` per environment with domain and Azure settings.

## Release

- Pull request: CI renders every example, validates the output against the XRDs and the provider schemas, and builds the package.
- Merge to main: CI pushes the next patch version and creates a GitHub release with the same tag.
- Renovate in talos-homelab bumps the package per environment: staging first, prod after review.

Render and validate locally (needs Docker):

```bash
crossplane composition render --include-full-xr examples/customer.yaml apis/customer/composition.yaml tests/functions.yaml \
  --required-resources examples/environmentconfig.yaml --crossplane-version v2.5.0 > /tmp/customer.yaml
for f in crossplane.yaml apis/*/definition.yaml; do echo ---; cat "$f"; done > /tmp/extensions.yaml
crossplane resource validate /tmp/extensions.yaml /tmp/customer.yaml
```

Kinds of other operators (CNPG, External Secrets, Cilium, Gateway API) show up as missing schemas, not as errors.

## Orders

In talos-homelab `kubernetes/customers/<env>/<customer>.yaml`, written by its `customer` workflow:

```yaml
apiVersion: customers.tim275.github.io/v1alpha1
kind: Customer
metadata:
  name: k100
spec:
  address: lab
  services: [n8n]
```

Hosts are `<address>-<service>.<domain>`. The address is a name the customer picks, never the customer number.
`spec.suspended: true` (workflow `cancel`) stops the services and keeps database and keys. Deleting the order removes
everything, including database, role, keys, Keycloak group and DNS record.

## Public access

```
internet ─► Cloudflare ─► tunnel ─► gateway ─► login (Keycloak realm customers) ─► service
                                          └──► /webhook/, /form/ without login
```

- DNS: each service gets a `DNSEndpoint` (CNAME to `edge.target` of the EnvironmentConfig), external-dns writes it.
  Switching away from the tunnel means changing `edge.target` and `edge.proxied`, nothing in the compositions.
- Login: `login.<domain>` serves only the realm `customers`. Every Customer gets a Keycloak group, every service its
  own client (provider-keycloak), and the gateway only lets in members of that customer's group.
- The workflow creates the user, adds them to the group and lets Keycloak mail the invitation. The e-mail address
  never lands in Git.

## Isolation

Every service runs in a `CustomerNamespace`, never in a Namespace of its own making:

- Pod Security `restricted` enforced
- ResourceQuota (default 1 CPU and 2Gi requested, 4Gi memory limit) and LimitRange defaults
- ingress only from the gateway, the namespace itself and the node (probes)
- egress only DNS, the namespace itself, Postgres when `postgres: true`, and 80/443 outside private ranges
- secrets only through the ClusterSecretStore `openbao-customers`. ESO logs in with the namespace's own ServiceAccount `eso`,
  and a templated policy limits it to `kv/customers/<namespace>/*`

Secrets of a service live in `kv/customers/<namespace>/`, for n8n `postgres`, `encryption-key` and `runners-auth-token`.
The database password is written from the namespace `postgres` through `openbao-customers-platform`.

## Adding a service

1. `apis/<name>instance/definition.yaml` and `composition.yaml` with a `CustomerNamespace`, plus `examples/<name>instance.yaml`
2. service name in the `services` enum of `apis/customer/definition.yaml` and in `$kinds` of `apis/customer/composition.yaml`
3. ClusterRole for the composed kinds in talos-homelab `kubernetes/platform/automation/crossplane/base/rbac-<name>instance.yaml`
4. for a web UI: Keycloak `Client`, `SecurityPolicy`, public routes and `DNSEndpoint` as in `apis/n8ninstance`
5. raise the minor version in `VERSION`

Settings a service needs go into new optional fields, existing orders keep working.
