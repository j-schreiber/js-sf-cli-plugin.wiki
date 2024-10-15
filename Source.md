* Makes maintenance of source easier

# Commands

## Source Deprecated Fetch

Identify all source (any supported component) that is "deprecated" (e.g. it was once in a package container, but got removed from package source - and SF did not remove it). Also allows to create `destructiveChanges.xml` to manually purge it.

## Source Deprecated Purge

Purge deprecated source - maybe scope deprecation for a package or a specific package version?

## Source Unpackaged Fetch

Identify and retrieve all source that is **not** in a package container. Store in source format.