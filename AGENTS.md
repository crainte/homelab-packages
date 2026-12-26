# Onigiri Package Authoring

This repository contains packages for Onigiri.

Onigiri package format 2 is the only supported package language.

Every package must explicitly declare:

```yaml
format: 2
```

Do not author or preserve format-1 syntax or compatibility behavior.

## Version and revision

Every package declares two identity axes:

```yaml
format: 2
name: knot-resolver
version: "6.5.0"   # the software/application release this package represents (quoted)
revision: 1.0.0    # the SemVer release of this Oni package definition
```

or, for packages that represent no independently versioned software (routes, issuers, secret stores, credentials, and packages bundling several independently versioned applications that no single version truthfully describes):

```yaml
format: 2
name: gateway-http-route
revision: 1.0.0
application: none
```

Rules:

- `version` is the software/application release represented by the package. Verify it against what the package actually delivers; never derive it from image tags, directory names, chart metadata, or labels without checking.
- `revision` is the SemVer release of the Oni package definition.
- Exactly one of `version` or `application: none`; never omit both, never declare both. Do not use the retired `application: {version: ...}` form.
- Repository directories are named by revision: `<name>/<revision>/package.yaml` declares exactly `name: <name>` and `revision: <revision>`. `version` does not have to match the directory.
- Every published revision is immutable. Never edit an existing `<package>/<revision>/` in place: any new package bytes require a new revision (a packaging-only fix keeps `version` and bumps `revision`; an application upgrade changes `version` and also needs a new revision).
- Multiple revisions may represent the same version.
- `index.yaml` (next to `repository.yaml`) lists every published revision with its complete-artifact digest and channels; `oni repo sync` rejects a snapshot without a valid one. After adding, moving or removing a revision, run `oni repo index` and commit the result; `oni repo index --check` must pass. A changed digest for a listed revision is refused: make a new revision instead of passing `--force`.
- When migrating or renaming a revision, move the directory (`git mv`) instead of copying it. Do not leave a superseded or pre-migration revision directory (for example one with no `revision:`) beside its successor: it is still scanned. Oni skips a revision that fails to load with a warning, but a stale directory is noise at best and a resolution failure on older Oni.
- `requires: <package-name>: <constraint>` matches the package's represented `version` for application packages (`postgresql: ^16`, `cert-manager: ^1.21.0`, `external-secrets: ^2.12.0`) through its implicit self capability.
- For `application: none` packages, the implicit self capability is revision-based (`letsencrypt-cloudflare: ^1.0.0` constrains its revision).
- Do not add explicit `provides:` merely to advertise a package's own version; the implicit self capability already does. Use explicit capabilities (`recursive-dns: "1"`) only for real abstractions shared by several implementations.


## Primary rule: use the package language, not raw Kubernetes objects

Prefer Onigiri's schema-backed resource collections for Kubernetes resources.

Examples include collections such as:

```yaml
deployments:
stateful-sets:
daemon-sets:
services:
network-policies:
pod-disruption-budgets:
service-accounts:
cluster-roles:
cluster-role-bindings:
config-maps:
```

and any other collection available from the package's Kubernetes/API scope.

Do **not** place an ordinary Kubernetes resource under:

```yaml
resources:
```

merely because writing the full Kubernetes object is familiar or easy.

`resources:` is an exceptional escape hatch.

Before using `resources:`, first determine whether the resource's GVK is available as a format-2 collection.

If it is available, use that collection.

For example, this is wrong:

```yaml
resources:
  - name: chrony
    object:
      apiVersion: v1
      kind: Service
      ...
```

Use the `services:` collection instead.

Likewise, do not put a normal `networking.k8s.io/v1 NetworkPolicy` under `resources:` when `network-policies:` is available.

## When `resources:` is acceptable

Use `resources:` only when the schema-backed collection cannot correctly represent the object.

Examples include:

- a collection-name collision or reserved Onigiri keyword makes the API unbindable;
- the API is intentionally outside the package's available API scope;
- explicit full-object control is required for a case that the generic/stdlib collection cannot represent;
- an existing documented Onigiri limitation requires the escape hatch.

Do not use `resources:` simply to avoid learning the collection syntax.

If you believe `resources:` is required, explain why before adding it.

## Kubernetes API scope

A package may author resources from:

```text
Kubernetes platform APIs
+ its own CRDs
+ APIs imported from directly selected required providers
```

API visibility is not transitive.

If package A requires B and B requires C, A does not automatically gain C's APIs.

Do not work around a missing API by dropping a raw object into `resources:`.

If the package legitimately authors that API, add the correct direct provider requirement.

## Preserve native Kubernetes shape

Format 2 is schema-backed.

If Kubernetes/OpenAPI can express a field, prefer the native field through the resource collection rather than inventing an Onigiri abstraction.

Author every collection item with real Kubernetes schema fields: `metadata`, `spec`, `data`, and so on. There is no Onigiri shorthand for containers, ports, mounts, probes, security contexts, storage, replicas, or labels. For example, write `spec.template.spec.containers[].securityContext`, never `security:`, and `metadata.labels`, never a root `labels:`.

The only Onigiri-specific keys on an item are `name`, the control keys (`when`, `unless`, `dependsOn`, `retention`, `prune`), and the relationship helpers `target:` (and `podOrdinal:`) on `services:` and `pod-disruption-budgets:`.

`imports:` pins the minimum Kubernetes platform whose schema a package needs for a kind (`deployment`, `statefulSet`, `configMap`, `service`, `podDisruptionBudget`). Keep it accurate.

Do not add new package-language abstractions merely to make Kubernetes YAML shorter.

## Selectors are package-owned application identity

For format-2 Deployments and StatefulSets, the package must author its Kubernetes selector.

Onigiri does not generate workload selectors from management identity.

Selectors must not contain:

```text
onigiri.dev/instance
onigiri.dev/workload
```

unless there is an extraordinary, explicitly documented application-level reason. Normally there is none.

Prefer the upstream application's actual stable selector when packaging upstream software.

The PodTemplate labels must satisfy the workload selector.

Do not make immutable selectors depend on deployment/project configuration.

## Services and PDBs

Use Onigiri's semantic relationships where available.

A Service targeting a workload should normally use the `services:` collection and target the workload rather than copying a raw Kubernetes Service object into `resources:`.

A PodDisruptionBudget should normally use `pod-disruption-budgets:` and target its workload.

Let Onigiri derive selectors from the package-authored workload selector where supported.

Only author an explicit Service/PDB selector when the desired Kubernetes semantics require it.

## Labels and annotations

Application labels belong to the package and should reflect the application/upstream project.

Examples:

```text
app.kubernetes.io/name
app.kubernetes.io/instance
app.kubernetes.io/component
```

Do not invent `onigiri.dev/*` application identity.

`onigiri.dev/config-revision` is an intentional Onigiri rollout mechanism and is not equivalent to management/tracking metadata.

## Inputs

Inputs parameterize deployment-specific values.

Good input examples:

```text
IP addresses
replica counts
storage sizes
hostnames
resource quantities
external names
```

Do not use inputs to change package identity or immutable workload selectors.

Use `$ref: inputs.<name>` where the package language supports it.

Consumers configure a package through `$`-sectioned config files (ADR 0017): `$inputs` sets the typed inputs the package declares, `$patches` patches resources the package already declares (map-by-name, never creating), `$images` overrides image repositories/tags (locked by `oni lock`) and `$children` configures the package's private children. Design inputs so a project rarely needs `$patches`, and declare images with a plain repository and tag so `$images` can override them; do not invent image-override inputs.

## Features versus configuration

Do not emulate optional package behavior with arbitrary raw resources.

Current rule:

```text
inputs    = parameterize existing behavior
features  = optional package-authored behavior
patches   = project escape hatch
resources = package-authoring escape hatch
```

Do not implement a new feature system or language construct during an ordinary package migration.

If existing package syntax cannot express genuinely optional behavior, report the limitation rather than inventing syntax.

## Package migrations

When migrating an existing Helm/manifests-based application:

1. inspect the upstream resources for the exact packaged version;
2. preserve stable Kubernetes identities, especially immutable selectors;
3. translate resources into format-2 collections;
4. preserve application semantics rather than copying YAML mechanically;
5. use direct provider requirements for APIs the package authors;
6. use `resources:` only for cases that cannot be represented correctly otherwise;
7. compare the rendered Oni output with the upstream manifests and classify intentional differences.

Do not mechanically turn each upstream YAML document into a `resources:` entry.

The purpose of migration is to model the package in Onigiri, not to embed a directory of raw manifests inside package.yaml.

## Source fragments

Large packages should use `sources:` to organize authored resource collections.

Source fragments are one authored package layer.

Their order is organizational, not precedence.

Do not use fragments as an override mechanism.

Do not put package metadata, graph intent, inputs, images, providers, or package requirements in fragments; those belong in `package.yaml`.

## Before finishing

Inspect the package for accidental raw-resource abuse.

In particular, search for:

```text
resources:
apiVersion:
kind:
onigiri.dev/instance
onigiri.dev/workload
```

Every remaining `resources:` entry must have a specific reason.

Validate the package using the normal Onigiri lock/check/render workflow and inspect the rendered output.

When modifying an existing package, avoid unrelated rendered changes.

Do not push or deploy unless explicitly requested.
