# Changelog

## [v1.39.4](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.39.4)

[Compare to previous version](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.39.3...v1.39.4)

### Bug Fixes

- avoid redundant managed certificate creation (#1424) ([f3c66bd](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/f3c66bd5a911f0c72fe1f6b1e5959d0bd655bb5c))

## [v1.39.3](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.39.3)

[Compare to previous version](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.39.2...v1.39.3)

### Bug Fixes

- **load-balancer**: name env vars in missing location error (#1405) ([9697df9](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/9697df9bdec88223221a1b2551d25f3109b88da3))
- **load-balancer**: trim spaces in comma separated annotations (#1411) ([2f59dd9](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/2f59dd98f69c3e023ee7883c3a336b245874b641))

## [v1.39.2](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.39.2)

[Compare to previous version](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.39.1...v1.39.2)

### Bug Fixes

- update Go to mitigate CVE-2026-111943 (#1395) ([7a215cf](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/7a215cfdee07d41611d262f3e1e792637c765239))

## [v1.39.1](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.39.1)

[Compare to previous version](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.39.0...v1.39.1)

### Upgrade note: leftover ExternalIP targets of Robot servers

If `load-balancer.hetzner.cloud/use-private-ip` is enabled, the Load Balancer targets the `InternalIP` of a Robot server. Since v1.31.0, the ExternalIP target of the server was kept as well, which could hide a broken private network setup. With this release, these leftover ExternalIP targets are removed on the first reconciliation after the upgrade.

Before upgrading, make sure the `InternalIP` targets of your Robot servers are healthy and can be added to the Load Balancer. Otherwise, these nodes no longer receive traffic. Follow the [guide to check for leftover ExternalIP targets](https://github.com/hetznercloud/hcloud-cloud-controller-manager/blob/main/docs/guides/robot/leftover-external-ip-targets.md) to find out if you are affected.

Clusters without Robot credentials are not affected.

### Bug Fixes

- **load-balancer**: log node name in robot target errors (#1385) ([f4f9a8d](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/f4f9a8de5c231a962229431c756df7b2b2a166fe))
- **load-balancer**: use correct op label in GetByID (#1384) ([53a9143](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/53a91434a88061a725fdae72e3986a1cc966b68a))
- **load-balancer**: respect context in attach retry delay (#1386) ([b7d833f](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/b7d833fc2cfaf2cd1bb6ccb89193e5c005c0d275))
- **load-balancer**: remove leftover ExternalIP targets of Robot servers when using private IPs (#1389) ([6cc2fe7](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/6cc2fe7bacbb63410b842005fd790380939e4cc6))

## [v1.39.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.39.0)

[Compare to previous version](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.38.0...v1.39.0)

### Load Balancers with Primary IPs

Load Balancers can now be created with existing [Primary IPs](https://docs.hetzner.cloud/changelog#2026-10-05-load-balancers-can-use-existing-primary-ips) instead of system managed public IPs. Because the Primary IPs exist on their own, a Load Balancer's public addresses can survive deleting and recreating the Service, so you don't have to change DNS records. Set the new Service annotations `load-balancer.hetzner.cloud/public-net-ipv4` and `load-balancer.hetzner.cloud/public-net-ipv6` to the ID of a Primary IP:

```yaml
metadata:
  annotations:
    load-balancer.hetzner.cloud/public-net-ipv4: "4711"
    load-balancer.hetzner.cloud/public-net-ipv6: "4712"
```

See the [Primary IPs guide](docs/guides/load-balancer/primary-ips.md) for details.

### Features

- **load-balancer**: await Load Balancer deletion action ([f57489e](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/f57489e8e5967b64bd807e0fb717cdb352fdc431))
- **load-balancer**: create Load Balancers with existing Primary IPs (#1374) ([4385a97](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/4385a97cea0f2a46ce02310eff8f4b3c4038b2d1))

## [v1.38.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.38.0)

[Compare to previous version](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.37.0...v1.38.0)

### Features

- support Kubernetes v1.37 ([f188865](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/f188865ae34204612ce6ac3b4018e955ea099fdd))

### Bug Fixes

- drop Kubernetes v1.33 support ([f188865](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/f188865ae34204612ce6ac3b4018e955ea099fdd))

## [v1.37.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.37.0)

[Compare to previous version](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.36.0...v1.37.0)

### IPv6 ExternalIP

We derive the IPv6 ExternalIP of a Node from the IPv6 subnet the server reports, by using the first address of that subnet. This is wrong for servers that use a different address out of their subnet, and Robot does not report a subnet for every server, in which case the Node got no IPv6 ExternalIP at all. You can now set the address explicitly through the Node annotation `instance.hetzner.cloud/external-ipv6`:

```bash
kubectl annotate node $NODE_NAME --overwrite \
  instance.hetzner.cloud/external-ipv6=2001:db8:1234::5
```

The annotation works for Cloud and Robot servers and takes precedence over the derived address. It requires IPv6 to be enabled for Node addresses via `HCLOUD_INSTANCES_ADDRESS_FAMILY`.

### Features

- **instances**: configure the IPv6 ExternalIP through a Node annotation ([8d6cdd8](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/8d6cdd82bb27c6885a66874486042349e8a97b1e))

### Bug Fixes

- **instances**: skip IPv6 ExternalIP for Robot servers without a subnet (#1337) ([3ec2945](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/3ec2945e7c1ace5129e09e51132d26aad51a2ca4))

## [v1.37.0-rc.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.37.0-rc.0)

[Compare to previous version](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.36.0...v1.37.0-rc.0)

### Features

- **instances**: configure the IPv6 ExternalIP through a Node annotation ([8d6cdd8](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/8d6cdd82bb27c6885a66874486042349e8a97b1e))

### Bug Fixes

- **instances**: skip IPv6 ExternalIP for Robot servers without a subnet (#1337) ([3ec2945](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/3ec2945e7c1ace5129e09e51132d26aad51a2ca4))

## [v1.36.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.36.0)

[Compare to previous version](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.35.0...v1.36.0)

### Features

- **load-balancer**: warn on deprecated Load Balancer Type ([b16f780](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/b16f780262446714c423d335396f960125a221bf))
- **load-balancer**: warn on unconfigured Load Balancer Type ([b16f780](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/b16f780262446714c423d335396f960125a221bf))

### Bug Fixes

- **load-balancer**: apply the service UID label to existing Load Balancers (#1325) ([ec2103a](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/ec2103afa51166f33670e65b11e9fcf024b5adc1))

## [v1.35.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.35.0)

[Compare to previous version](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.34.0...v1.35.0)

### Zone Label

The `datacenter` property was removed from the Server object (see [changelog](https://docs.hetzner.cloud/changelog#2026-07-01-removing-datacenters). For backwards compatibility, we statically compute the datacenter from the location to fill the `topology.kubernetes.io/zone` and `failure-domain.beta.kubernetes.io/zone` labels. In the next major release we will stop setting these values. To stop setting these values now, you can set the environment variable `HCLOUD_INSTANCES_ZONE_LABEL_ENABLED=false`. See [here](docs/guides/zone-label.md) for more details.

### Features

- **helm**: allow annotations on the service account (#1295) ([f4bf0d3](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/f4bf0d32a33e2d166ae7e83c6fb963077332eefe))
- **load-balancer**: support http timeout-idle annotation (#1301) ([926a08a](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/926a08a6bec9c0e1c577a97f56783e60e3aefe62))
- **load-balancer**: improve error logs on invalid input (#1301) ([926a08a](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/926a08a6bec9c0e1c577a97f56783e60e3aefe62))
- **node**: make the zone label configurable (#1311) ([8c2952e](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/8c2952e3c18af0593f7ea20fb5bf09bbd51e768a))

## [v1.34.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.34.0)

[Compare to previous version](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.33.0...v1.34.0)

### Features

- **chart**: expose podSecurityContext and securityContext values (#1258) ([ebd8cd4](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/ebd8cd42b6bc5af0acc0c86035ae8cf1e66e604a))

### Bug Fixes

- **routes**: reject IPv6 routes early (#1280) ([0cba535](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/0cba53560b14ec8d1db986c8083232a142c0f104))
- drop warning for untagged clouds (#1281) ([574262f](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/574262f1e7b47b60b3ebfebfa0ab928abc8891db))

## [v1.33.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.33.0)

### Changed

Renamed `HCLOUD_SERVER_CACHE_TTL` to `HCLOUD_SERVER_CACHE_MAX_AGE`. The server cache lifetime is now configured via `HCLOUD_SERVER_CACHE_MAX_AGE` (default 10s). Individual controllers may override this default for specific lookups — for example, the routes controller uses a longer max age. Action required: if you set `HCLOUD_SERVER_CACHE_TTL`, switch to `HCLOUD_SERVER_CACHE_MAX_AGE`; the old variable is no longer recognized.

### Removed

Removed the `hcops/AllServersCache.*` operation metrics. The legacy AllServersCache was replaced by the shared server cache, so the following `cloud_controller_manager_operations_total` series labeled op="hcops/AllServersCache.*" are no longer emitted:
- `hcops/AllServersCache.ByID`
- `hcops/AllServersCache.ByName`
- `hcops/AllServersCache.ByPrivateIP`
- `hcops/AllServersCache.getCache`
- `hcops/AllServersCache.refreshCache`

They are superseded by the new server cache metric `cloud_controller_manager_server_cache_requests_total`, a counter partitioned by subsystem, mode, and result:

- subsystem: instances_v2, routes (or none when unset)
- mode: all, one, off
- result: hit, miss

```
cloud_controller_manager_server_cache_requests_total{subsystem="instances_v2", mode="all", result="hit"}
cloud_controller_manager_server_cache_requests_total{subsystem="routes",       mode="all", result="miss"}
```

Update any dashboards or alerts referencing the old op series accordingly.

### Features

- **cache**: replace TTL with max-age
- **cache**: use server cache in routes controller

### Bug Fixes

- **cache**: when api returns not found do not return an expired entry (#1271)

## [v1.32.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.32.0)

### Cache Server Lookups in Node Controllers

This release introduces an experimental server cache to reduce Hetzner Cloud API calls. During an experimental phase, breaking changes on those features may occur within minor releases.

The node and node lifecycle controllers look up Servers by ID or name, generating significant API traffic during cluster scaling. A new cache sits between the controllers and the API to serve these lookups, reducing the number of requests.

It is enabled by default since we believe the implementation is safe in practice, but is experimental and may see breaking changes within minor releases. Configure it via environment variables:

- `HCLOUD_SERVER_CACHE_MODE` (`all` | `one` | `off`, default `all`):

  - `all` — fetch all Servers once and serve lookups from the snapshot until the TTL expires.
  - `one`  — cache each Server individually with its own expiration.
  - `off`  — disable caching; every lookup hits the API.
- `HCLOUD_SERVER_CACHE_TTL` (duration, default `10s`): lifetime of cached entries (e.g. `30s`, `2m`); values above a minute are not recommended.

### Features

- **instances**: cache server lookups to reduce API calls (#1252)

## [v1.31.1](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.31.1)

### Bug Fixes

- routes controller on node name drift (#1221)

## [v1.31.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.31.0)

### Features

- **robot**: allow Robot support without API credentials for IP-based LB targets (#1163)
- **helm**: allow customizing chart deployment strategy (#1190)
- support Kubernetes v1.36
- drop support for Kubernetes v1.32

### Bug Fixes

- **helm**: remove permissions for persistentvolumes (#1203)
- **route**: error handling on locked networks (#1215)

## [v1.30.1](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.30.1)

### Datacenter Deprecation

The `server.datacenter` field is deprecated and will be removed from the API response after July 2026: https://docs.hetzner.cloud/changelog#2025-12-16-phasing-out-datacenters

To avoid a breaking change in HCCM, we decided to statically map from the old location names to the existing datacenter names for the `topology.kubernetes.io/zone` label. For new locations we will return the location name without a `-dcxx` suffix.

Deployments of `hcloud-cloud-controller-manager` that are not updated when the field is removed from the API will **panic** with the following error:

"Observed a panic" panic="runtime error: invalid memory address or nil pointer dereference" panicGoValue="\"invalid memory address or nil pointer dereference\""

We have published an RFC which details how we want to continue utilizing the labels `topology.kubernetes.io/zone` and `topology.kubernetes.io/region`: https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/1146#issuecomment-3919929223

### Bug Fixes

- statically map deprecated datacenter names (#1159)

## [v1.30.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.30.0)

### Features

- support Kubernetes v1.35
- drop support for Kubernetes v1.31

### Bug Fixes

- **load-balancer**: wait for action of managed certificate (#1144)

## [v1.29.2](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.29.2)

### Bug Fixes

- tcp service created for service with unsupported load balancer protocol (#1129)

## [v1.29.1](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.29.1)

### Bug Fixes

- respect proxy protocol default from config for load balancer status (#1131)

## [v1.29.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.29.0)

### Watch-Based Route Reconciliation

Previously, route reconciliation is performed at a fixed interval of 30s. This leads to unnecessary API requests, as a `GET /v1/networks/{id}` call is triggered every 30s, even when no changes have occurred.

Upstream, we have contributed an event-driven approach, similar to the mechanisms used by other controllers such as the Load Balancer controller. With this new approach, route reconciliation is triggered by node additions, node deletions, or changes to a node’s `PodCIDRs` or `Addresses`. Additionally, to ensure consistency, reconciliation still occurs periodically at a randomized interval between 12 and 24 hours.

#### Enabled by default

This feature is now **enabled by default**.

If you encounter any problems you can disable the feature by setting the following Helm value:

`args.feature-gates=CloudControllerManagerWatchBasedRoutesReconciliation=false`

### Global Load Balancer Defaults

Configure cluster-wide defaults for Load Balancers via the extended `HCLOUD_LOAD_BALANCERS_*` env vars. These values automatically apply during Load Balancer creation and reconciliation whenever annotations are omitted. Learn more about it in the [reference documentation](docs/reference/load_balancer_envs.md)

### Features

- extend environment variables for default load balancer configuration (#1052)
- enable watch based route reconciliation by default (#1112)

## [v1.28.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.28.0)

### Updated ClusterRole for HCCM

We have introduced a custom `ClusterRole` for the HCCM component, based on the [upstream recommendation from sig-cloud-provider](https://kubernetes.io/docs/concepts/architecture/cloud-controller/#authorization-miscellaneous).

To ensure a smooth transition, we renamed the `ClusterRoleBinding` by adding the `:restricted` suffix. This change was necessary because the `roleRef` field in a `ClusterRoleBinding` is immutable, which would otherwise cause errors during a Helm upgrade.

As a result, users who deploy HCCM using the provided Kubernetes manifests must manually delete the old `ClusterRoleBinding` after applying the updated manifests. Users deploying via the Helm chart do **not** need to take any action.

```bash
kubectl delete clusterrolebindings.rbac.authorization.k8s.io system:hcloud-cloud-controller-manager
```

### Features

- **helm**: use custom ClusterRole
- configurable metrics address (#1055)

### Bug Fixes

- add client-side timeouts to hcloud and robot clients (#1058)

## [v1.28.0-rc.1](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.28.0-rc.1)

### Updated ClusterRole for HCCM

We have introduced a custom `ClusterRole` for the HCCM component, based on the [upstream recommendation from sig-cloud-provider](https://kubernetes.io/docs/concepts/architecture/cloud-controller/#authorization-miscellaneous).

Due to this change, users who deploy HCCM using the provided Kubernetes manifests must manually remove the old ClusterRoleBinding after applying the updated manifests. Users deploying via the Helm chart do not need to perform any migration steps.

```bash
kubectl delete clusterrolebindings.rbac.authorization.k8s.io system:hcloud-cloud-controller-manager
```

## [v1.28.0-rc.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.28.0-rc.0)

### Updated ClusterRole for HCCM

We have introduced a custom `ClusterRole` for the HCCM component, based on the [upstream recommendation from sig-cloud-provider](https://kubernetes.io/docs/concepts/architecture/cloud-controller/#authorization-miscellaneous).

Because of this change, a simple `helm upgrade` may fail due to immutable fields in the existing `ClusterRoleBinding`. To ensure a successful upgrade, you must delete the existing `ClusterRoleBinding` before upgrading. **This will make HCCM temporarily unavailable until the new version is deployed. Please avoid making any changes to the clusters, especially node- or service-related modifications, during this time.**

```bash
kubectl delete clusterrolebindings.rbac.authorization.k8s.io system:hcloud-cloud-controller-manager
```

### Features

- **helm**: use custom ClusterRole
- configurable metrics address (#1055)

### Bug Fixes

- add client-side timeouts to hcloud and robot clients (#1058)

## [v1.27.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.27.0)

### Attach Load Balancer to a Subnet

If your CCM is configured for a Private Network, Load Balancers can now join one of its subnets. To place a Load Balancer in a specific subnet, use the new `load-balancer.hetzner.cloud/private-subnet-ip-range` annotation. Learn more about this feature [here](./docs/guides/load-balancer/private-networks.md).

### Watch-Based Route Reconciliation (Experimental)

Currently, route reconciliation is performed at a fixed interval of 30s. This leads to unnecessary API requests, as a `GET /v1/networks/{id}` call is triggered every 30s, even when no changes have occurred.

Upstream we have proposed an event-driven approach, similar to the mechanism used by other controllers such as the Load Balancer Controller. With this new approach, route reconciliation is triggered on node additions, node deletions, or when the `PodCIDRs` or `Addresses` of nodes change. Additionally, to ensure consistency, reconciliation will still occur periodically at a randomized interval between 12 and 24 hours.

We are close to merging a [Kubernetes Enhancement Proposal (KEP)](https://github.com/kubernetes/enhancements/pull/5289). Furthermore, a pull request containing the implementation is already open in the Kubernetes repository.

#### Forked Upstream Libraries

In this release, we replaced the upstream `controller-manager` and `cloud-provider` libraries with our own forks. These forks are based on the upstream `v0.34.1` release (aligned with Kubernetes v1.34.1) and include our patches on top.

#### Enabling the Feature

This feature is **disabled by default** and will not affect existing deployments unless explicitly enabled. We recommend testing it in a non-production environment before considering use in production.

As the KEP has not yet been reviewed for production readiness, the feature gate name may change in an upcoming release. Since this feature is marked as experimental, such changes will not be considered breaking.

To enable the feature, set the following Helm value:

`args.feature-gates=CloudControllerManagerWatchBasedRoutesReconciliation=true`

### Features

- watch-based route reconciliation (#970)
- set dns config via helm chart values (#1027)
- support Kubernetes v1.34 and drop v1.30  (#1037)
- **load-balancer**: attach load balancer to specific subnetwork (#1031)

### Bug Fixes

- feature gate cannot be enabled (#980)

## [v1.27.0-alpha.1](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.27.0-alpha.1)

This release introduces an experimental feature to address #395.

### Watch-Based Route Reconciliation (Experimental)

Currently, route reconciliation is performed at a fixed interval of 30s. This leads to unnecessary API requests, as a `GET /v1/networks/{id}` call is triggered every 30s, even when no changes have occurred.

Upstream we have proposed an event-driven approach, similar to the mechanism used by other controllers such as the Load Balancer Controller. With this new approach, route reconciliation is triggered on node additions, node deletions, or when the `PodCIDRs` or `Addresses` of nodes change. Additionally, to ensure consistency, reconciliation will still occur periodically at a randomized interval between 12 and 24 hours.

We are close to merging a Kubernetes Enhancement Proposal (KEP). Furthermore, a work-in-progress pull request containing the implementation is already open in the Kubernetes repository.

#### Forked Upstream Libraries

In this release, we replaced the upstream `controller-manager` and `cloud-provider` libraries with our own forks. These forks are based on the upstream `v0.33.2` release (aligned with Kubernetes v1.33.2) and include our patches on top.

#### Enabling the Feature

This feature is **disabled by default** and will not impact existing deployments unless explicitly enabled. We **do not recommend** running this feature in production environments at this stage. However, we welcome early testers who can try it in non-critical setups. Running with this feature active is enough for us to analyze its impact. No additional feedback is required.

To enable the feature, set the following Helm value:

`args.feature-gates=CloudControllerManagerWatchBasedRoutesReconciliation=true`

### Bug Fixes

- feature gate cannot be enabled (#980)

## [v1.27.0-alpha.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.27.0-alpha.0)

This release introduces an experimental feature to address #395.

### Watch-Based Route Reconciliation (Experimental)

Currently, route reconciliation is performed at a fixed interval of 30 seconds. This leads to unnecessary API requests, as a `GET /v1/networks/{id}` call is triggered every 30 seconds, even when no changes have occurred.

Upstream we have proposed an event-driven approach, similar to the mechanism used by other controllers such as the Load Balancer Controller. With this new approach, route reconciliation is triggered on node additions, node deletions, or when the `PodCIDRs` or `Addresses` of nodes change. Additionally, to ensure consistency, reconciliation will still occur periodically at a randomized interval between 12 and 24 hours.

We are close to merging a [Kubernetes Enhancement Proposal (KEP)](https://github.com/kubernetes/enhancements/pull/5289). Furthermore, a [work-in-progress pull request](https://github.com/kubernetes/kubernetes/pull/131220) containing the implementation is already open in the Kubernetes repository.

#### Forked Upstream Libraries

In this release, we replaced the upstream `controller-manager` and `cloud-provider` libraries with our own forks. These forks are based on the upstream `v0.33.2` release (aligned with Kubernetes v1.33.2) and include our patches on top.

#### Enabling the Feature

This feature is **disabled by default** and will not impact existing deployments unless explicitly enabled. We **do not recommend** running this feature in production environments at this stage. However, we welcome early testers who can try it in non-critical setups. Running with this feature active is enough for us to analyze its impact. No additional feedback is required.

To enable the feature, set the following Helm value:

`args.feature-gates=CloudControllerManagerWatchBasedRoutesReconciliation=true`

### Features

- watch-based route reconciliation (#970)

## [v1.26.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.26.0)

### Features

- add Kubernetes v1.33 and remove EOL version v1.29 (#934)
- **helm**: add value to disable ClusterRoleBinding for out-of-cluster install (#962)

## [v1.25.1](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.25.1)

### Bug Fixes

- binaries are missing in the release (#930)

## [v1.25.1-rc.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.25.1-rc.0)

### Bug Fixes

- binaries are missing in the release (#930)

## [v1.25.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.25.0)

### Features

- **helm**: support custom priorityClassName (#908)
- **helm**: support imagePullSecrets (#907)

## [v1.24.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.24.0)

### Improved Robot Support in hcloud-cloud-controller-manager

The hcloud-cloud-controller-manager now forwards `InternalIPs` by default on Robot nodes when the `--node-ip` flag is used. If the provided IP is not already registered as an `ExternalIP` and matches the expected address family, it will be forwarded automatically during initialization.

This allows the use of vSwitch IPs in private networks and Load Balancers.

🔗 Learn more in our updated [Robot documentation](./docs/robot.md)
📘 Follow our [how-to-guide](./docs/how-to-robot-vswitch-load-balancer.md) to set up Load Balancers with vSwitch IPs.

### Features

- **robot**: forward InternalIPs by default on Robot nodes (#865)
- **load-balancer**: enable use-private-ip annotation for Robot servers (#898)

### Bug Fixes

- **load-balancer**: don&#39;t print entire node object when adding robot target (#904)

## [v1.23.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.23.0)

### Features

- add support and tests for Kubernetes 1.32 (#846)

### Bug Fixes

- **metrics**: do not emit kubernetes_build_info metric (#849)

## [v1.22.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.22.0)

This release includes an extension of our current metrics to also include the internals of `k8s.io/cloud-provider` with respect to the work queue depth and requests to the Kubernetes API.

Besides having all data available, this will also help us with debugging [#661](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/661).

### Features

- **metrics**: add metrics from cloud-provider library (#824)
- **load-balancer**: emit warning if unsupported port protocol is configured (#828)
- allow arbitrary length API tokens (#752)

## [v1.21.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/releases/tag/v1.21.0)

### Feature Highlights &amp; Upgrade Notes

#### Load Balancer IPs set to Private IPs

If networking support is enabled, the load balancer IPs are now populated with the private IPs, unless the `load-balancer.hetzner.cloud/disable-private-ingress` annotation is set to `true`. Please make sure that you configured the annotation according to your needs, for example if you are using `external-dns`.

#### Provided-By Label

We introduced a the label `instance.hetzner.cloud/provided-by`, which will be automatically added to all **new** nodes. This label can have the values `cloud` or `robot` to distinguish between our products. We use this label in the csi-driver to ensure the daemonset is only running on cloud nodes. We recommend to add this label to your existing nodes with the appropriate value.

- `kubectl label node $CLOUD_NODE_NAME instance.hetzner.cloud/provided-by=cloud`
- `kubectl label node $ROBOT_NODE_NAME instance.hetzner.cloud/provided-by=robot`

#### Load Balancer IPMode Proxy

Kubernetes KEP-1860 added a new field to the Load Balancer Service Status that allows us to mark if the IP address we add should be considered as a Proxy (always send traffic here) and VIP (allow optimization by keeping the traffic in the cluster).

Previously Kubernetes considered all IPs as VIP, which caused issues when when the PROXY protocol was in use. We have previously recommended to use the annotation `load-balancer.hetzner.cloud/hostname` to workaround this problem.

We now set the new field to `Proxy` if the PROXY protocol is active so the issue should no longer appear. If you  only added the `load-balancer.hetzner.cloud/hostname` annotation for this problem, you can remove it after upgrading.

Further information:

- https://github.com/kubernetes/enhancements/issues/1860
- https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/160#issuecomment-788638132

### Features

- **service**: Specify private ip for loadbalancer (#724)
- add support &amp; tests for Kubernetes 1.31 (#747)
- **helm**: allow setting extra pod volumes via chart values  (#744)
- **instance**: add label to distinguish servers from Cloud and Robot (#764)
- emit event when robot server name and node name mismatch (#773)
- **load-balancer**: Set IPMode to &#34;Proxy&#34; if load balancer is configured to use proxy protocol (#727) (#783)
- **routes**: emit warning if cluster cidr is misconfigured (#793)
- **load-balancer**: ignore nodes that don&#39;t use known provider IDs (#780)
- drop tests for kubernetes v1.27 and v1.28

### Bug Fixes

- populate ingress private ip when disable-private-ingress is false (#715)
- wrong version logged on startup (#729)
- invalid characters in label instance-type of robot servers (#770)
- no events are emitted as broadcaster has no sink configured (#774)

### Kubernetes Support

This version was tested with Kubernetes 1.29 - 1.31. Furthermore, we dropped v1.27 and v1.28 support.

## [1.20.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.19.0...v1.20.0) (2024-07-08)


### Features

* add support & tests for Kubernetes 1.29 ([#600](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/600)) ([e8fabda](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/e8fabda9ab2e607bcb9a88a7e4e3454d10f1e2a0))
* add support & tests for Kubernetes 1.30 ([#679](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/679)) ([0748b6e](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/0748b6e4457227cea77c733b897ce63e0aa0da9b))
* drop tests for kubernetes v1.25 ([#597](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/597)) ([58261ec](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/58261ec84252da0291770095081fbf49c3e6f659))
* drop tests for kubernetes v1.26 ([#680](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/680)) ([9c4be01](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/9c4be01659d8ed2607c410639fa8719aedb22c2a))
* emit Kubernetes events for error conditions ([#598](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/598)) ([e8f9199](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/e8f9199975fe4a458f962a73caa4e4a7091093ee))
* **helm,manifests:** only specify container args instead of command ([#691](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/691)) ([2ba4058](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/2ba40588d3b3b44ac3c0fa4ff9ae9e9fd3336cc9))
* **helm:** allow setting affinity for deployment ([#686](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/686)) ([1a8ea95](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/1a8ea95571a0048c96160756b0d1c40f1a8a8b70))
* read HCLOUD_TOKEN from file ([#652](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/652)) ([a4343b8](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/a4343b84ea3fc6662f1f263f41325eea2e749c41))


### Bug Fixes

* **routes:** many requests for outdated routes by rate limiting ([#675](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/675)) ([e283b7d](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/e283b7deea83bc8bd9b20ad8d098884da3eda554))

## [1.19.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.18.0...v1.19.0) (2023-12-07)


### Features

* **chart:** add daemonset and node selector ([#537](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/537)) ([a94384f](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/a94384feb782529e4f0c2424fb037704f495fb83))
* **config:** stricter validation for settings `HCLOUD_LOAD_BALANCERS_ENABLED`, `HCLOUD_METRICS_ENABLED` & `HCLOUD_NETWORK_ROUTES_ENABLED` ([#546](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/546)) ([335a2c9](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/335a2c98e5ad1ca97e8e17e5eaebf2906cda8e60))
* **helm:** remove "v" prefix from chart version ([#565](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/565)) ([f11aa0d](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/f11aa0df8056e7c406fd214570e032820f0559d7)), closes [#529](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/529)
* **load-balancer:** handle planned targets exceedings max targets ([#570](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/570)) ([8bb131f](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/8bb131ff66dcd657b6d3e58f0937a7f266553667))
* remove unused variable NODE_NAME ([#545](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/545)) ([a659408](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/a65940830c4c92d53e55df9258a4bcc0a0a72abe))
* **robot:** handle ratelimiting with constant backoff ([#572](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/572)) ([2ddc201](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/2ddc201a6134f91a11e555d6fcbc2d2048b669a6))
* support for Robot servers ([#561](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/561)) ([65dea11](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/65dea11f93ce6ff413cea468b3c8d59487dde346))

## [1.19.0-rc.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.18.0...v1.19.0-rc.0) (2023-12-01)


### Features

* **chart:** add daemonset and node selector ([#537](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/537)) ([a94384f](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/a94384feb782529e4f0c2424fb037704f495fb83))
* **config:** stricter validation for settings `HCLOUD_LOAD_BALANCERS_ENABLED`, `HCLOUD_METRICS_ENABLED` & `HCLOUD_NETWORK_ROUTES_ENABLED` ([#546](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/546)) ([335a2c9](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/335a2c98e5ad1ca97e8e17e5eaebf2906cda8e60))
* **helm:** remove "v" prefix from chart version ([#565](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/565)) ([f11aa0d](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/f11aa0df8056e7c406fd214570e032820f0559d7)), closes [#529](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/529)
* **load-balancer:** handle planned targets exceedings max targets ([#570](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/570)) ([8bb131f](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/8bb131ff66dcd657b6d3e58f0937a7f266553667))
* remove unused variable NODE_NAME ([#545](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/545)) ([a659408](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/a65940830c4c92d53e55df9258a4bcc0a0a72abe))
* **robot:** handle ratelimiting with constant backoff ([#572](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/572)) ([2ddc201](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/2ddc201a6134f91a11e555d6fcbc2d2048b669a6))
* support for Robot servers ([#561](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/561)) ([65dea11](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/65dea11f93ce6ff413cea468b3c8d59487dde346))

## [1.18.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.17.2...v1.18.0) (2023-09-18)


### Features

* build with Go 1.21 ([#516](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/516)) ([7bf7e71](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/7bf7e7165ce5f603463ab7bbc0f623bff774aff0))
* **chart:** configure additional tolerations ([#518](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/518)) ([0d25cb6](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/0d25cb6cb5313b5ac82c1343de657e08255ef76a)), closes [#512](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/512)
* **chart:** support running multiple replicas with leader election ([4b18ee5](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/4b18ee55b7d7b3ad7df2ad14e88a56c7fc7bb1b6))
* **load-balancer:** Add new node-selector annotation ([#514](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/514)) ([db2e6dc](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/db2e6dc46a2aa7e691e2ecb125dc770dc8963799))
* test against kubernetes v1.28 and drop v1.24 ([#500](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/500)) ([3adf781](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/3adf78150e71081c6e2b3199b8aae5c21ff5bac2))

## [1.17.2](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.17.1...v1.17.2) (2023-08-18)


### Bug Fixes

* **deploy:** do not bind webhook port 10260 ([#495](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/495)) ([52c5f38](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/52c5f38836d7b98e81bd650f2b0f537242431f4c))

## [1.17.1](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.17.0...v1.17.1) (2023-07-19)


### Bug Fixes

* **deploy:** make last resource name configurable ([#477](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/477)) ([79ee405](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/79ee4051c2aff00c0977788e337ef6bbabe5eb92))
* **deploy:** manifests have wrong namespace "default" ([#476](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/476)) ([d800781](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/d8007810844a34aa2910fd7370febf3b2c79f0ab)), closes [#475](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/475)

## [1.17.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.16.0...v1.17.0) (2023-07-18)


### Features

* **helm:** allow to set labels and annotations for podMonitor ([#471](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/471)) ([5dad655](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/5dad655dd6f7091ea96ccbe6443f3f74a0d7c7ae))
* upgrade to hcloud-go v2 e4352ec  ([5a066a1](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/5a066a1825b1a10015bb481ccc164a65f508fe6d))


### Bug Fixes

* **helm-chart:** resource namespace and name ([#462](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/462)) ([0c4eee6](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/0c4eee63d2263cd4a6fa999da50b9c8734c4fa15))
* **routes:** deleting wrong routes when other server has same private IP ([#472](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/472)) ([5461038](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/546103879336e86ade1f2217f33003aa125bdb98)), closes [#470](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/470)

## [1.16.0](https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.15.0-rc.0...v1.16.0) (2023-06-16)


### Features

* **helm:** allow to manually set network name or ID ([#458](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/458)) ([8410277](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/841027753b1ae140471a4bc862cad425daf725dc))


### Bug Fixes

* **ci:** qemu binfmt wrappers during release ([#421](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/421)) ([84a7541](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/84a754170eab6ed8f91035c84692d9cd82712254))
* **routes:** Only delete routes in the Cluster CIDR ([#432](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/432)) ([c35d292](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/c35d292b72003bd48203a6fa0fa476113633406a))


### Continuous Integration

* setup release-please ([#437](https://github.com/hetznercloud/hcloud-cloud-controller-manager/issues/437)) ([bbec89e](https://github.com/hetznercloud/hcloud-cloud-controller-manager/commit/bbec89ef9e1c6bf75b06dec4abdafc14afe549c9))

## v1.15.0

Affordable, sustainable & powerful! 🚀You can now get one of our Arm64 CAX servers to optimize your operations while minimizing your costs!
Discover Ampere’s efficient and robust Arm64 architecture and be ready to get blown away with its performance. 😎

Learn more: https://www.hetzner.com/news/arm64-cloud

### What's Changed
* fix(deps): update kubernetes packages to v0.26.3 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/404
* chore(deps): update golangci/golangci-lint docker tag to v1.52.0 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/405
* feat(helm): env var config by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/406
* chore(chart): basic README by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/407
* fix(chart): README typo by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/409
* chore(deps): update golangci/golangci-lint docker tag to v1.52.1 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/410
* chore(deps): update actions/stale action to v8 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/411
* chore(deps): update golangci/golangci-lint docker tag to v1.52.2 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/413
* refactor: Update & Fix golangci-lint by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/408
* feat: new dev/test environment by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/414
* fix(ci): run e2e tests on main by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/416
* feat(goreleaser): produce OCI manifest images by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/417
* feat: publish ARM container images by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/420


**Full Changelog**: https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.14.2...v1.15.0

## v1.15.0-rc.0

### What's Changed
* fix(deps): update kubernetes packages to v0.26.3 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/404
* chore(deps): update golangci/golangci-lint docker tag to v1.52.0 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/405
* feat(helm): env var config by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/406
* chore(chart): basic README by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/407
* fix(chart): README typo by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/409
* chore(deps): update golangci/golangci-lint docker tag to v1.52.1 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/410
* chore(deps): update actions/stale action to v8 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/411
* chore(deps): update golangci/golangci-lint docker tag to v1.52.2 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/413
* refactor: Update & Fix golangci-lint by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/408
* feat: new dev/test environment by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/414
* fix(ci): run e2e tests on main by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/416
* feat(goreleaser): produce OCI manifest images by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/417


**Full Changelog**: https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.14.2...v1.15.0-rc.0

## v1.14.2

### What's Changed
* chore: multiple improvements to the release process by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/394
* feat(helm): configurable image by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/396
* chore: README / comment cleanups by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/397
* feat(chart): metrics + PodMonitor support by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/399
* chore(deps): update actions/setup-go action to v4 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/400
* feat(chart): configurable cmdline args by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/401
* fix: handle nil servers in InstanceV2 #398 by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/402
* fix: many API requests from Routes controller by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/403


**Full Changelog**: https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.14.1...v1.14.2

## v1.14.1

### What's Changed
* fix(ci): wrong version published when two tags point to same commit  by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/392


**Full Changelog**: https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.14.0...v1.14.1

## v1.14.0

### The release pipeline for this version was broken and no Docker Image was actually published. Please use v1.14.1 instead.

### Notable Changes

* Significantly reduced the number of Requests made to the Hetzner Cloud API. While this does not solve all cases of API rate limits, the situation should be better than before.
  * feat: add InstancesV2 interface by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/385
  * refactor: unnecessary API call in instance reconciliation by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/386

### All Changes
* chore: add apricote as codeowner by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/335
* feat: test against Kubernetes v1.26 by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/334
* ci: stop logging api token by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/336
* chore: update codeowner to use groups by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/345
* fix(deploy): node.kubernetes.io/not-ready taint is NoExecute by @flokli in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/344
* Bump golang.org/x/text from 0.3.7 to 0.3.8 by @dependabot in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/346
* chore(deps): Bump golang.org/x/net from 0.0.0-20220225172249-27dd8689420f to 0.7.0 by @dependabot in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/352
* chore(deps): Bump github.com/emicklei/go-restful from 2.9.5+incompatible to 2.16.0+incompatible by @dependabot in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/343
* test(e2e): fix flake when LB health checks have not passed by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/354
* feat: drop support for Kubernetes v1.23 by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/350
* docs: fix skaffold guide by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/348
* docs(lb): reference existing lb #351 by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/353
* Configure Renovate by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/355
* chore(deps): update alpine docker tag to v3.17 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/357
* fix(deps): update module github.com/stretchr/testify to v1.8.2 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/356
* chore(deps): update golang docker tag to v1.20 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/359
* chore(deps): update golangci/golangci-lint docker tag to v1.51.2 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/360
* fix(deps): update module github.com/hetznercloud/hcloud-go to v1.40.0 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/361
* chore(deps): update actions/setup-go action to v3 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/367
* chore(deps): update docker/login-action action to v2 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/369
* chore(deps): update docker/setup-buildx-action action to v2 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/370
* chore(deps): update goreleaser/goreleaser-action action to v4 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/371
* fix(deps): update kubernetes packages to v0.26.2 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/365
* chore(deps): update actions/stale action to v7 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/368
* chore(deps): update actions/checkout action to v3 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/364
* fix(deps): update module golang.org/x/crypto to v0.6.0 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/366
* fix(deps): update module k8s.io/klog/v2 to v2.90.0 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/363
* chore: initial basic helm chart by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/375
* fix(deps): update module k8s.io/klog/v2 to v2.90.1 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/374
* chore(chart): resources configurable via values.yaml by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/376
* chore: basic .gitpod.yml by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/377
* fix(ci): main branch rename by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/379
* feat: add packaged helm chart to release artifacts by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/378
* refactor(e2e): remove dev-ccm manifests by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/380
* fix(deps): update module github.com/hetznercloud/hcloud-go to v1.41.0 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/383
* feat(ci): publish helm chart to repository by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/381
* fix(deps): update module golang.org/x/crypto to v0.7.0 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/382
* feat: add InstancesV2 interface by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/385
* fix: self-reported version not correct by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/387
* chore(ci): run e2e on public workers by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/388
* refactor: unnecessary API call in instance reconciliation by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/386
* test: use actual test cases by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/389
* ci: fix goreleaser helm chart config by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/390
* ci: build helm repo index by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/391

### New Contributors
* @apricote made their first contribution in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/335
* @renovate made their first contribution in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/355
* @samcday made their first contribution in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/375

**Full Changelog**: https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.13.2...v1.14.0

## v1.14.0-rc.0

### Notable Changes

* Significantly reduced the number of Requests made to the Hetzner Cloud API. While this does not solve all cases of API rate limits, the situation should be better than before.
  * feat: add InstancesV2 interface by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/385
  * refactor: unnecessary API call in instance reconciliation by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/386

### What's Changed
* chore: add apricote as codeowner by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/335
* feat: test against Kubernetes v1.26 by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/334
* ci: stop logging api token by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/336
* chore: update codeowner to use groups by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/345
* fix(deploy): node.kubernetes.io/not-ready taint is NoExecute by @flokli in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/344
* Bump golang.org/x/text from 0.3.7 to 0.3.8 by @dependabot in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/346
* chore(deps): Bump golang.org/x/net from 0.0.0-20220225172249-27dd8689420f to 0.7.0 by @dependabot in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/352
* chore(deps): Bump github.com/emicklei/go-restful from 2.9.5+incompatible to 2.16.0+incompatible by @dependabot in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/343
* test(e2e): fix flake when LB health checks have not passed by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/354
* feat: drop support for Kubernetes v1.23 by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/350
* docs: fix skaffold guide by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/348
* docs(lb): reference existing lb #351 by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/353
* Configure Renovate by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/355
* chore(deps): update alpine docker tag to v3.17 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/357
* fix(deps): update module github.com/stretchr/testify to v1.8.2 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/356
* chore(deps): update golang docker tag to v1.20 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/359
* chore(deps): update golangci/golangci-lint docker tag to v1.51.2 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/360
* fix(deps): update module github.com/hetznercloud/hcloud-go to v1.40.0 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/361
* chore(deps): update actions/setup-go action to v3 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/367
* chore(deps): update docker/login-action action to v2 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/369
* chore(deps): update docker/setup-buildx-action action to v2 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/370
* chore(deps): update goreleaser/goreleaser-action action to v4 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/371
* fix(deps): update kubernetes packages to v0.26.2 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/365
* chore(deps): update actions/stale action to v7 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/368
* chore(deps): update actions/checkout action to v3 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/364
* fix(deps): update module golang.org/x/crypto to v0.6.0 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/366
* fix(deps): update module k8s.io/klog/v2 to v2.90.0 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/363
* chore: initial basic helm chart by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/375
* fix(deps): update module k8s.io/klog/v2 to v2.90.1 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/374
* chore(chart): resources configurable via values.yaml by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/376
* chore: basic .gitpod.yml by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/377
* fix(ci): main branch rename by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/379
* feat: add packaged helm chart to release artifacts by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/378
* refactor(e2e): remove dev-ccm manifests by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/380
* fix(deps): update module github.com/hetznercloud/hcloud-go to v1.41.0 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/383
* feat(ci): publish helm chart to repository by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/381
* fix(deps): update module golang.org/x/crypto to v0.7.0 by @renovate in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/382
* feat: add InstancesV2 interface by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/385
* fix: self-reported version not correct by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/387
* chore(ci): run e2e on public workers by @samcday in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/388
* refactor: unnecessary API call in instance reconciliation by @apricote in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/386

### New Contributors
* @apricote made their first contribution in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/335
* @renovate made their first contribution in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/355
* @samcday made their first contribution in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/375

**Full Changelog**: https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.13.2...v1.14.0-rc.0

## v1.13.2

### What's Changed
* Fix PTR update for load balancer by @ym in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/315

### New Contributors
* @ym made their first contribution in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/315

**Full Changelog**: https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.13.1...v1.13.2

## v1.13.1

### What's Changed
* Add skaffold for 1 click debugging + update k8s gitlab versions by @4ND3R50N in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/314
* Update hcloud go to v1.35.3 by @LKaemmerling in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/317
* Fix goreleaser by @4ND3R50N in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/318


**Full Changelog**: https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.13.0...v1.13.1

## v1.13.0

### What's Changed
* Update k8s dependencies to v0.20.13 by @fhofherr in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/260
* Use our own Runners by @LKaemmerling in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/261
* feat: allow setting of reverse DNS records by @morremeyer in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/274
* Use Go 1.18 by @LKaemmerling in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/293
* Update K8s/k3s Support Matrix by @LKaemmerling in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/294
* Update Dependencies by @LKaemmerling in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/295
* Update hcloud-go and fix possible crash cases for servers with flexib… by @LKaemmerling in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/296
* Metrics for Hetzner API calls by @maksim-paskal in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/303
* Raise cache reload timeout limit by @4ND3R50N in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/309
* Update to Go 1.19 by @LKaemmerling in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/311
* Prioritize IPv4 address family by dual-stack by @rastislavs in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/306
* Migrate to priorityClassName API by @onpaws in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/283
* Flag to disable network routes by @maksim-paskal in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/304
* Update all non k8s related dependencies to last versions by @LKaemmerling in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/312
* Add support for k8s 1.25 by @LKaemmerling in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/313

### New Contributors
* @morremeyer made their first contribution in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/274
* @maksim-paskal made their first contribution in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/303
* @4ND3R50N made their first contribution in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/309
* @rastislavs made their first contribution in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/306
* @onpaws made their first contribution in https://github.com/hetznercloud/hcloud-cloud-controller-manager/pull/283

**Full Changelog**: https://github.com/hetznercloud/hcloud-cloud-controller-manager/compare/v1.12.1...v1.13.0

## v1.12.1

### Changelog

* 1b33f524 Prepare Release v1.21.1
* 9fa68870 Update hcloud-go to v1.33 (#255)
* ff044e93 deploy: add missing operator: Exists (#251)
* 7c9948b6 Bump k8s.io/kubernetes from 1.18.3 to 1.18.19 (#243)
* 451703ae Testsetup: Unify with CSI Driver test setup suite (#244)
* 635cf10a Update docs (#240)
* f21278cc Health Check: Set healthcheck port to destination port if no port was defined via annotation (#239)


### Docker images

- `docker pull hetznercloud/hcloud-cloud-controller-manager:v1.12.1`

## v1.12.0

### Changelog

* 580c9db9 Prepare Release v1.12.0
* 9d259b9b Bring IPv6 flag in line with private ingress flag (#237)
* 7728df20 add explanation for private node IPs (#219)
* 3f1a081f Build and test with go 1.17 (#235)
* 867e2377 Ignore stale routes on RouteList (#238)
* fb6b551c Use Metadata Client provided by hcloud-go (#234)
* bcf0e74e Update README for kube-proxy IPVS information (#213)
* 6f30ee1d Update hcloud-go to v1.28.0


### Docker images

- `docker pull hetznercloud/hcloud-cloud-controller-manager:v1.12.0`

## v1.11.1

### Changelog

* b721e5ae fix release asset version


### Docker images

- `docker pull hetznercloud/hcloud-cloud-controller-manager:latest`
- `docker pull hetznercloud/hcloud-cloud-controller-manager:v1.11.1`

## v1.11.0

### Changelog

* 659f728c Use ::1 host of the IPv6 subnet as the instance address
* f8d6673c Support for IPv6 NodeAddresses
* 32f602a0 Apply review results
* 354f8f85 Add Master is attached to configured Network check on controller boot.
* 1e444837 Fix typo in log message (#207)
* bf44907b Improving documentation
* e52a79be Update README.md to include Networks support
* 0d3274ca Fix for typo in hcloud command
* 1641943b Fix glob for deployment yamls


### Docker images

- `docker pull hetznercloud/hcloud-cloud-controller-manager:latest`
- `docker pull hetznercloud/hcloud-cloud-controller-manager:v1.11.0`

## v1.10.0

### Changelog

* b54847b9 Add option to disable IPv6 for load balancers
* 13cac638 Add #190 to yaml templates


### Docker images

- `docker pull hetznercloud/hcloud-cloud-controller-manager:latest`
- `docker pull hetznercloud/hcloud-cloud-controller-manager:v1.10.0`

## v1.10.0-rc2

### Changelog

* f40fa216 Fix generation of deployment yamls


### Docker images

- `docker pull hetznercloud/hcloud-cloud-controller-manager:latest`
- `docker pull hetznercloud/hcloud-cloud-controller-manager:v1.10.0-rc2`

## v1.10.0-rc1

### Changelog

* a0e90cae Automate release process
* 96013341 Tolerate node-role.kubernetes.io/control-plane:NoSchedule taints


### Docker images

- `docker pull hetznercloud/hcloud-cloud-controller-manager:latest`
- `docker pull hetznercloud/hcloud-cloud-controller-manager:v1.10.0-rc1`

## v1.9.1

* Fix: add correct version number to config files

## v1.9.0

* Add support for setting load balancer values via cluster-wide defaults: `HCLOUD_LOAD_BALANCERS_LOCATION`, `HCLOUD_LOAD_BALANCERS_NETWORK_ZONE`, `HCLOUD_LOAD_BALANCERS_DISABLE_PRIVATE_INGRESS`, `HCLOUD_LOAD_BALANCERS_USE_PRIVATE_IP` (#125)
* Fix: allow referencing certificates by name (#116)
* Update build to go 1.16
* Update hcloud-go to 1.25.0
* Fix: Creating a Route may fail because of stale cache
* Add support for Hetzner Cloud Managed Certificates

## v1.8.1

* Fix: excessive calls to `/v1/servers` endpoint.

## v1.8.0

* Fix: nil pointer dereference when Load Balancers were disabled
* Update hcloud-go to 1.22.0
* Update build to go 1.15
* Fix: update default health check (#87)
* Fix: Ignore protected Load Balancers on deletion instead of raising an error

You can update by running
```
### for Networks Version
kubectl apply -f https://raw.githubusercontent.com/hetznercloud/hcloud-cloud-controller-manager/master/deploy/ccm-networks.yaml

### for without Networks
https://raw.githubusercontent.com/hetznercloud/hcloud-cloud-controller-manager/master/deploy/ccm.yaml

```

## v1.7.0

* Fix: nil pointer dereference when Network was not found
* Update hcloud-go to 1.20.0
* Add `HCLOUD_LOAD_BALANCERS_ENABLED` env variable to disable the Load
  Balancer feature, per default the Load Balancers are enabled.
* Use defaults if health check annotations are not set.
* Add support for changing the Load Balancer type

## v1.6.1

* Add missing support Load Balancer sticky sessions
* Fix wrong parsing of health check timeout and interval

## v1.6.0

* Add support for hcloud Load Balancer
* Update kubernetes dependencies to v1.16.2
* Update build to go 1.14

You can find a detailed description for the new Load Balancers under https://github.com/hetznercloud/hcloud-cloud-controller-manager/blob/master/docs/load_balancers.md

## v1.5.1

- Add better error handling and validation for certain errors related to wrong API tokens

## v1.5.0

* Add Support for Kubernetes 1.16

## v1.4.0

* Add Networks Support


This release was tested on Kubernetes 1.15.x.

## v1.3.0

* Kubernetes 1.11 and 1.12 are now supported
* update hcloud-go to 1.12.0

## v1.2.0

- update hcloud-go to v1.4.0
- update kubernetes dependencies to v1.9.3

## v1.1.0

* update kubernetes dependencies to v1.9.2

## v1.0.0

* initial release
