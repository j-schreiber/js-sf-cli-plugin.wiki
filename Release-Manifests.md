A release manifest is a **complete definition** of all packages and unpackaged metadata that should be present on the target org. The manifest describes the desired state, not the things that change with this release. Commands in this hierarchy let you generate, validate and install release manifests.

## Understanding the manifest

The manifest can be stored in the root folder as `release-manifest.yaml` or in a dedicated folder. By convention, all naming follows `snake_case`. A single manifest is rolled out through all environments (e.g. Dev, UAT, Prod). A rollout is complete, if all environments in your [Org Hierarchy](https://github.com/j-schreiber/js-sf-cli-plugin/wiki/Glossar#Org-Hierarchy) are in sync.

```yaml
environments:
  dev: admin@example.com.dev
  qa: admin@example.com.qa
  prod: admin@example.com
packages:
  apex_utils:
    type: Unlocked
    package_id: 0Ho...
    version: 1.30.3
  lwc_utils:
    type: Unlocked
    package_id: 0Ho...
    version: 1.0.0
  core_crm:
    type: Unlocked
    package_id: 0Ho...
    version: 3.1.2
    post_install:
```

### Environments

Environments are the fundamental link between your [Org Hierarchy]() and the release manifest.

### Packages

## Manifest generate

Reserved for future use

## Manifest validate

Reserved for future use

## Manifest rollout

