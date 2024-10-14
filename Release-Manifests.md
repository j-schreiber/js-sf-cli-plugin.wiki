A release manifest is a **complete definition** of all packages and unpackaged metadata that should be present on the target org. The manifest describes the desired state, not the things that change with this release.

Commands in this hierarchy let you generate, validate and install release manifests.

# Understanding a manifest

The manifest can be stored in the root folder as `release-manifest.yaml` or in a dedicated folder. By convention, all naming follows `snake_case`. A single manifest is rolled out through all environments (e.g. Dev, UAT, Prod). A rollout is complete, if all environments in your [Org Hierarchy](https://github.com/j-schreiber/js-sf-cli-plugin/wiki/Glossar#org-hierarchy) are in sync.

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
    skip_if_installed: false
  lwc_utils:
    type: Unlocked
    package_id: 0Ho...
    version: 1.0.0
  core_crm:
    type: Unlocked
    package_id: 0Ho...
    version: 3.1.2
  pims:
    type: Unlocked
    version: 2.1.1
    package_id: ...
```

## Environments Object

Environments are the fundamental link between your [Org Hierarchy](https://github.com/j-schreiber/js-sf-cli-plugin/wiki/Glossar#org-hierarchy), your pipeline implementation, and the release manifest. Environments are optional, they only need to be defined, if you want to deploy different source based on the target environment.

The engine evaluates the username of the target org it is currently deploying to. If it finds a match in the `environments` object, this match can be used for downstream tasks (such as package overrides).

## Packages Object

The packages object is an ordered list of packages. Each package is evaluated individually. Each entry consists of an arbitrary name for the package (e.g. `utils`, `sales`, `order_management`, etc) and the package's definition.

### Properties

Individual parameters that are applied when a package object is evaluated.

`skip_if_installed` (Optional, Default: `true`): If the desired package version is already installed on the target, this package is skipped. When a package is skipped, its overrides are skipped as well.

`package_id` (Required): ...

`version` (Required): ...

`type` (Required): ...

### Overrides

Each package can **optionally** specify overrides that are deployed after the package is installed. Deploying this source is part of the _package rollout_. It usually consists of object overrides, email templates, or email alerts. Things that need to be packaged and installed with the package, but need to be altered on the target org after installation.

When configuring overrides, you have two options: A single source path or a mapping of source paths per environment.

A single source path is always deployed after install, regardless of the target environment:

```yaml
pims:
  overrides: src/package-overrides/pims/main
```

Individual paths for each environment can be specified for every env in the `environments` object. If you define individual paths, the engine only deploys mapped environments. In other words: If you define `prod` in your `environments` object, but do not specify a path for `prod` in package overrides, no post install source will be deployed, if the package is installed on `prod`.

```yaml
pims:
    overrides:
      dev: src/package-overrides/pims/dev
      qa: src/package-overrides/pims/dev
      prod: src/package-overrides/pims/main
```

Overrides are only deployed, if the package was installed.

# Handling Installation Keys

Installation keys are treated as secrets. You can't set them via command parameters or hard-code them in the manifest file. Instead, they are set as environment variables. Your plan file defines the variable name that is read for the installation key. If a package does not define an installation key variable name in the manifest, the engine tries to install it without a key.

```yaml
pims:
  package_id: 0Ho0X0000000000AAA
  installation_key: PIMS_INSTALLATION_KEY
core_crm:
  package_id: 0Ho0X0000000001AAA
  installation_key: CORE_INSTALLATION_KEY
```

If you want to run the command locally, you can store installation keys in a file and set the key-file as a parameter for the rollout command. For example, create a file `keys.env` in a folder `secrets` in your project with your installation keys.

```bash
# your actual installation keys - don't commit this!
PIMS_INSTALLATION_KEY=TJHfwVFUGw...
CORE_INSTALLATION_KEY=xiEdLdUQGoQ...
etc
```

Now, you can use this file when running the rollout command.

```bash
sf jsc manifest rollout --manifest my-org-manifest.yaml --installation-keys secrets/keys.env
```

# Command Concepts

## Manifest generate

Reserved for future use

## Manifest validate

Reserved for future use

## Manifest rollout

placeholder
