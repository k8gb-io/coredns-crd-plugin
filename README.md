# k8s_crd

A CoreDNS plugin that is very similar to [k8s_external](https://coredns.io/plugins/k8s_external/) but supporting DNSEndpoint external resource.

**This project is a modification of [k8s_gateway](https://github.com/ori-edge/k8s_gateway) plugin, adopted with DNSEndpoint client.**

This plugin relies on it's own connection to the k8s API server and doesn't share any code with the existing [kubernetes](https://coredns.io/plugins/kubernetes/) plugin. The assumption is that this plugin can now be deployed as a separate instance (alongside the internal kube-dns) and act as a single external DNS interface into your Kubernetes cluster(s).

## Description

`k8s_crd` resolves Kubernetes resources with their external IP addresses based on zones specified in the configuration. This plugin will resolve the following type of resources:

| Kind | Matching Against | External IPs are from |
| ---- | ---------------- | -------- |
| DNSEndpoint | FQDNs from `.spec.endpoints[].dnsName` matching configured zones | `.spec.endpoints[].targets` |

Supports A and TXT queries, plus zone-apex SOA and NS responses. Other query
types can return NODATA responses.

This plugin is **NOT** supposed to be used for intra-cluster DNS resolution and does not contain the default upstream [kubernetes](https://coredns.io/plugins/kubernetes/) plugin.

## Install

The recommended installation method is using the helm chart provided in the repo:

```shell
helm install exdns ./charts/coredns
```

## Configure

```text
k8s_crd [ZONE...]
```

Optionally, you can specify what kind of resources to watch, default TTL to return in response and a default name to use for zone apex, e.g.

```text
k8s_crd example.com {
    ttl 10
    apex dns1
}
```

## Resolving order

### GeoIP

In case dnsEndpoint object's target has a label of `strategy: geoip` CoreDNS `k8s_crd` plugin will respond in a special way:

* Assuming record has multiple IPs associated with it, and DNS message comes with edns0 `CLIENT-SUBNET` option.
* CoreDNS will compare the specified field tag(s) for IP extracted from `CLIENT-SUBNET` option against available Endpoint.Targets
* Return only IPs where tags match
* If IP has no common tag, all entries are returned.
* CoreDNS must be supplied with a specially crafted GeoIP database in MaxMind DB format and mounted (at `/geoip.mmdb` by default, configured via the `geodatafilepath` plugin option). Refer to [./terratest/geogen](./terratest/geogen) for examples. Using the MaxMind GeoLite2 database is supported using the necessary `geodatafield` to configure the field to use as required.

#### Single Field Matching

For simple GeoIP matching using a single field:

```text
k8s_crd example.com {
    geodatafilepath /geoip.mmdb
    geodatafield country.iso_code
    ...
}
```

#### Hierarchical Multi-Level Matching

For hierarchical matching with multiple fields in priority order, use `geodatafields` (plural). The plugin will try each field in order and return matches from the first field that produces results:

```text
k8s_crd example.com {
    geodatafilepath /geoip.mmdb
    geodatafields country.iso_code continent.code
    ...
}
```

**Note:** If both `geodatafield` and `geodatafields` are specified, `geodatafields` takes precedence. For backward compatibility, `geodatafield` (singular) is still supported.

### Weight Round Robin

To enable the weight round robin you have to set the configuration to weight load-balancer:

```text
k8s_crd example.com {
    loadbalance weight
    ...
}
```

The dnsEndpoint must also contain information about the percentage distribution per region
and their IP addresses. Thanks to this, the weight round-robin module will know in which
order to return IP addresses. Addresses with high probability will often be at the top of
DNS responses, while those with low probability will be at the bottom.

```yaml
labels:
    strategy: roundrobin
    weight-eu-0-50: 10.0.0.1
    weight-eu-1-50: 10.0.0.2
    weight-za-0-0:  10.10.0.1
    weight-us-0-50: 10.20.0.1
```

For more information about balancing, please visit our [go-weight-shuffling](https://github.com/k8gb-io/go-weight-shuffling
) module.

### In-cluster clients

These options distinguish local in-cluster clients from external clients, to
support geoIP locality with overlay networks.

* `localcidrs CIDR...` - `A` record queries whose client address (the EDNS
  client subnet if set, else the source IP) matches `localcidrs` are answered
  with the `localtargets.<host>` record (or `localtargets-<host>`, which older
  k8gb versions publish), which only contains healthy frontends from the local
  cluster. Setting it turns the feature on. Don't put the address of a node, a
  CNI gateway or anything else that rewrites the source of outside traffic in
  `localcidrs`: outside clients that send no EDNS client subnet would then be
  answered as in-cluster clients.
* `localgeoip IP` - if there is no healthy local frontend (or the strategy is
  not in `localstrategies`), CoreDNS looks up the GeoIP DB with this address
  instead of the client's. This would generally be set to the IP of the node
  via the downward API (e.g. `localgeoip {$NODE_IP}`, with `NODE_IP` set from
  `status.hostIP` in the pod's environment), as long as that IP belongs to a
  correctly tagged subnet in the GeoIP DB. This results in getting a healthy
  frontend from another cluster. It only affects records with the `geoip`
  strategy.
* `localstrategies STRATEGY...` - controls which strategies benefit from this
  functionality. It defaults to `geoip` only. `roundRobin`, `failover` and
  `weighted` can be added, but this is generally not desirable: a failover
  secondary would serve its own clients while the primary is healthy, and a
  cluster at weight 0 would still serve its own clients. A record with any
  `weight-*` label counts as `weighted`. The weighted round robin plugin then
  logs a skipped reshuffle for each in-cluster answer, because the local answer
  has fewer addresses than the weight labels.

Other query types, and clients outside `localcidrs`, get the normal answer.
A client whose source IP is in `localcidrs` but whose EDNS client subnet is
not is treated as an external client.

Any client can send an EDNS client subnet, so only use ranges in `localcidrs`
that clients outside the cluster don't send.

For example, kube-dns can set the EDNS client subnet when it forwards the zone:

```text
example.com:53 {
    rewrite edns0 subnet set 32 128 # send the source IP of the pod using ECS
    forward . <k8gb CoreDNS ClusterIP>
}
```

Without an EDNS client subnet the source IP is used instead. For example, run
a second listener on k8gb CoreDNS that forwards the zone to the main listener
over loopback, with `localcidrs 127.0.0.0/8`.

## Build

See [CONTRIBUTING.md](CONTRIBUTING.md) for toolchain requirements, a build from
a fresh checkout, tests, defect reporting, and review requirements. See
[ARCHITECTURE.md](ARCHITECTURE.md) for component and interface documentation,
[DEPENDENCY.md](DEPENDENCY.md) for dependency management, and
[SECURITY.md](SECURITY.md) for private vulnerability reporting and security updates.

### With compile-time configuration file

```shell
git clone https://github.com/coredns/coredns
cd coredns
vim plugin.cfg
# Replace lines with kubernetes and k8s_external with k8s_crd:github.com/k8gb-io/coredns-crd-plugin
go generate
go build
./coredns -plugins | grep k8s_crd
```

### With external golang source code

```shell
git clone https://github.com/k8gb-io/coredns-crd-plugin.git
cd coredns-crd-plugin
go build cmd/coredns.go
./coredns -plugins | grep k8s_crd
```

For more details refer to [this CoreDNS doc](https://coredns.io/2017/07/25/compile-time-enabling-or-disabling-plugins/)

## Notes regarding Zone Apex and NS server resolution

Due to the fact that there is not nice way to discover NS server's own IP to respond to A queries, as a workaround, it's possible to pass the name of the LoadBalancer service used to expose the CoreDNS instance as an environment variable `EXTERNAL_SVC`. If not set, the default fallback value of `external-dns.kube-system` will be used to look up the external IP of the CoreDNS service.
