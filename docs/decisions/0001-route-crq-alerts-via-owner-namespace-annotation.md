---
status: "proposed"
date: 2026-11-30
---

# Route CRQ alerts through an owner-namespace annotation on the CRQ

## Context and Problem Statement

`QuotaBreached` and `CrqResourcePressure` (`charts/pac-quota-controller/templates/prometheus/alertingrules.yaml`)
should page the team that owns the ClusterResourceQuota. PAC routes alerts per namespace: each tenant namespace has an
`AlertmanagerConfig` (`pac-namespaces` `chart/templates/alertmanagerconfig.yaml`) that only matches alerts carrying its
own `namespace` label.

A CRQ is cluster-scoped and selects many namespaces (`cerebro` selects 18 on wc-beta-gm, `nitro-web` 337). The
aggregate metrics (`pac_quota_controller_crq_total_usage`, `crq_used`, `crq_hard`) are one series per
`(crq_name, resource)` with no tenant namespace. The alerts carried `namespace="pac-quota-controller"` from the
scrape target, matched no tenant config, and paged Watchtower through the cluster catchall service. The
`exported_namespace` relabel in `pac` (`addons/releases/pac-quota-controller/common/servicemonitor.yaml`) does nothing
for these metrics because they have no `namespace` label of their own.

Which namespace should a CRQ-level alert carry, and who decides it?

## Considered Options

* Owner-namespace annotation on the CRQ, exported as `namespace` on `pac_quota_controller_crq_used`
* Fan out: join with per-namespace `crq_usage` and fire one alert per selected namespace
* Pick a namespace in PromQL, e.g. the one using the most (`topk`)
* Keep the `exported_namespace` relabel and add more metrics to it

## Decision Outcome

Chosen option: "Owner-namespace annotation on the CRQ", because it gives one alert per breach, sent to a namespace the
CRQ's owner chose.

* The controller reads `quota.powerapp.cloud/owner-namespace` (`api/v1alpha1.OwnerNamespaceAnnotation`) and exports it
  as the `namespace` label of `pac_quota_controller_crq_used` (`internal/controller/clusterresourcequota_controller.go`,
  `pkg/metrics/metrics.go`). A changed owner drops the old series (`metrics.SetCRQOwner`).
* Both alerts use `chart.crqUsageAlertExpr` (`charts/pac-quota-controller/templates/_helpers.tpl`), computed from
  `crq_used / crq_hard`.
* The ServiceMonitor scraping the controller sets `honorLabels: true`, so the exported `namespace` wins over the
  scrape target's. This replaces the per-metric `exported_namespace` relabels in `pac`.
* A CRQ without the annotation keeps the controller's namespace and goes to Alertmanager's default route, as before.
* `pac-namespaces` sets the annotation for every CRQ it renders (`chart-crq`, `jsonnet/namespaces.libsonnet`).

### Consequences

* Good, because one breach is one page, sent to the team that owns the quota.
* Good, because the routing contract is an annotation the CRQ author controls, not label plumbing in the scrape config.
* Bad, because the CRQ author must keep the annotation pointing at a namespace that exists and has PagerDuty enabled.
  A wrong value falls back to the default route, so it fails toward Watchtower, not toward silence.

### Confirmation

`make test-alerts` runs promtool tests (`test/prometheus/alertingrules_test.yaml`) that check the owner reaches the
alert's `namespace` label. In production, `QuotaBreached`
incidents should land on the owner's PagerDuty service, not the cluster catchall.

## Pros and Cons of the Options

### Fan out to every selected namespace

* Good, because no new annotation is needed.
* Bad, because one breach pages once per namespace: up to 18 pages for `cerebro`, across staging, production and PR
  services.
* Bad, because the existing `group_left(namespace)` join in `CrqResourcePressure` failed on every multi-namespace CRQ
  ("many-to-many matching not allowed"). Fixing that means `group_right`, which is the fan-out above.

### Pick a namespace in PromQL

* Good, because no new annotation is needed.
* Bad, because the chosen namespace can change between evaluations, which resets `for` and re-fires the alert.

### Extend the `exported_namespace` relabel

* Bad, because the aggregate metrics have no tenant namespace to relabel. This is what caused the problem.
* Bad, because every new namespaced metric needs another relabel rule. `honorLabels: true` covers all of them; the
  controller exports no other label that collides with a target label (`job`, `instance`, `pod`, `service`, ...).

## More Information

* PagerDuty incident #891299 (`QuotaBreached`, `cerebro`, wc-beta-gm) paged Watchtower.
* Earlier attempt: powerhome/pac-quota-controller#174 (closed). This decision keeps its alerting part and leaves out
  the breaking metrics change.
