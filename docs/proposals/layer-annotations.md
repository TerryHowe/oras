# Proposal: Layer and Config Annotations from the Command Line

## Overview

This proposal adds two flags to `oras push` and `oras attach`: `--layer-annotation` sets an annotation on the layer created from one file argument, and `--config-annotation` sets an annotation on the config descriptor. `--annotation` is unchanged and keeps setting manifest annotations only.

Tracking issue: [#2031](https://github.com/oras-project/oras/issues/2031). An implementation that extends `--annotation` instead is in [#2083](https://github.com/oras-project/oras/pull/2083); this proposal explains why a separate flag is preferred.

## Problem Statement & Motivation

`--annotation` only sets manifest annotations. Layer and config annotations can only be set with `--annotation-file`, a JSON file that maps `$manifest`, `$config` or a file name to key-value pairs:

```json
{
  "$manifest": { "key": "value" },
  "$config": { "key": "value" },
  "hi.txt": { "key": "value" }
}
```

In scripts and CI, where the annotation values are computed per file, users have to generate this file, pass it, and clean it up, only to set one annotation on one layer. This is clumsy in a loop over many pushes.

Users also try `--annotation "hi.txt:key=value"`, which looks like it should work. It succeeds without any warning and adds a manifest annotation whose key is `hi.txt:key`, which is hard to spot.

### Goals

- Set layer and config annotations without an annotation file.
- Target the same layer that a file name key in `--annotation-file` targets, with the same path-matching rules.
- Keep the meaning of every command that works today unchanged.

### Non-Goals

- Combining inline annotations with `--annotation-file`. See [Future Work](#future-work).
- Setting annotations on layers of an existing artifact. `oras attach` creates a new manifest and does not change the subject's layers.
- Annotations on entries of an image index. `oras manifest index create` and `update` keep `--annotation` for the index itself only.

## Background & Context

Annotations are string key-value pairs on a descriptor or manifest ([image-spec annotations](https://github.com/opencontainers/image-spec/blob/v1.1.1/annotations.md)). The image spec recommends reverse domain notation for keys, but it does not restrict the characters a key may contain. A key such as `com.example:build=1` is valid, and `oras push --annotation "com.example:build=1"` stores it on the manifest today.

Internally, ORAS already keeps annotations per target (`$manifest`, `$config` or a file name), and `oras push` and `oras attach` already apply file-scoped annotations to the matching layers. Only the flag parsing is missing.

File arguments have the form `<path>[:<media type>]`. The media type is split off at the **last** colon, so a path can itself contain colons, for example `build:1/a.txt:text/plain` is the path `build:1/a.txt`. On Windows, absolute paths start with a drive letter such as `C:\`.

## Scenarios

1. **Per-file metadata in CI.** A release job pushes several binaries in one artifact and sets `org.opencontainers.image.source` and a checksum annotation on each layer, computed in the job, without writing a JSON file.
2. **Renaming a layer.** A user pushes `./build/out.tar.gz` and sets `org.opencontainers.image.title=app.tar.gz` on its layer, so it is pulled as `app.tar.gz`.
3. **Annotating the config.** A user attaches an SBOM with a custom config file and records the generator version on the config descriptor.

## Existing Solutions or Expectations

- **`--annotation-file`**: supports every target, but needs a file.
- **Process substitution**, `--annotation-file <(echo '{...}')`: avoids a temporary file on Unix shells, but needs JSON quoting and does not work in every shell or on Windows.
- **Other tools**: `docker buildx` uses a prefix on the value, `--annotation "manifest:key=value"` or `"index:key=value"`, to pick a target. Its targets are a fixed set of words. ORAS targets are file paths, which can contain any character, so a prefix on `--annotation` cannot be parsed reliably (see [Alternatives](#alternatives-considered)).

## Proposal

### User Experience

```bash
# Manifest annotation (unchanged)
oras push localhost:5000/hello:v1 hi.txt --annotation "key=value"

# Annotation on the layer created from hi.txt
oras push localhost:5000/hello:v1 hi.txt --layer-annotation "hi.txt:key=value"

# Annotation on the config descriptor
oras push localhost:5000/hello:v1 hi.txt --config-annotation "key=value"

# All three together, several annotations per layer
oras push localhost:5000/hello:v1 hi.txt bye.txt:text/plain \
  --annotation "org.opencontainers.image.description=greetings" \
  --layer-annotation "hi.txt:lang=en" \
  --layer-annotation "hi.txt:org.opencontainers.image.title=hello.txt" \
  --layer-annotation "bye.txt:lang=fr" \
  --config-annotation "generator=example"

# oras attach takes the same flags
oras attach --artifact-type doc/example localhost:5000/hello:v1 sbom.json \
  --layer-annotation "sbom.json:format=spdx"
```

New flags on `oras push` and `oras attach`:

| Flag | Format | Target |
|---|---|---|
| `--annotation`, `-a` | `key=value` | manifest (unchanged) |
| `--layer-annotation` | `<file>:key=value` | the layer created from the file argument `<file>` |
| `--config-annotation` | `key=value` | the config descriptor |

Both new flags can be repeated, like `--annotation`.

### Parsing `--layer-annotation`

The value is `<file>:<key>=<value>`. It is not split at the first colon, because file paths and annotation keys can both contain colons. Instead:

1. Each file argument is reduced to its path, without the media type, as `oras push` already does. For example `bye.txt:text/plain` gives `bye.txt`.
2. The flag value is split at each of its colons in turn, starting from the last one. The first, and so longest, prefix that names one of those paths is the target, and the rest after that colon is `<key>=<value>`. File names may contain `=` or `:`.
3. `<key>=<value>` is split at the first `=`, as in `--annotation`. The value may contain `=` and `:`.

A prefix names a path if both are the same after cleaning, so `./hi.txt` and `hi.txt` target the same layer. This is the rule `--annotation-file` uses for its file name keys, so both flags target the same layer for the same spelling.

Examples, with the file arguments `hi.txt`, `build:1/a.txt:text/plain` and `-` (standard input):

| Flag value | Target | Key | Value |
|---|---|---|---|
| `hi.txt:key=value` | `hi.txt` | `key` | `value` |
| `hi.txt:com.example:key=value` | `hi.txt` | `com.example:key` | `value` |
| `hi.txt:url=https://example.com/?a=b` | `hi.txt` | `url` | `https://example.com/?a=b` |
| `build:1/a.txt:key=value` | `build:1/a.txt` | `key` | `value` |
| `-:key=value` | standard input | `key` | `value` |

### Validation

Each of these is an error, reported before anything is pushed:

- A `--layer-annotation` whose value does not start with any file argument's path followed by `:`. The error lists the file arguments, so a typo is easy to see. An annotation is never silently dropped or moved to another target.
- A missing `=`, or an empty key, in any of the three flags. The message names the flag.
- The same key twice for the same target. The same key on different targets is allowed.
- Any of the three inline flags together with `--annotation-file`. Today `--annotation` and `--annotation-file` cannot be combined, and the new flags follow the same rule, so no precedence rules between the two are needed.

### Titles and Config

The new flags produce exactly the annotations that the same entries in `--annotation-file` would produce, so every existing rule applies unchanged:

- `org.opencontainers.image.title` on a layer sets the name the file is stored and pulled under.
- `org.opencontainers.image.title` on the config is checked against the layer names, as it is today.
- `--config-annotation` applies to the config given with `--config`, or to the empty config ORAS creates when `--config` is not given.
- On `oras attach`, a command with only `--config-annotation` and no files, config or manifest annotations is still rejected with "neither file nor annotation provided", as a config-only annotation file is today.

### Alternatives Considered

| Option | Problem |
|---|---|
| **Prefix on `--annotation`**, `--annotation "hi.txt:key=value"` ([#2083](https://github.com/oras-project/oras/pull/2083)) | Changes the meaning of commands that work today. `--annotation "com.example:build=1"` would become a layer annotation for a file named `com.example`, and fail or be dropped. `oras manifest index create` shares the flag and would be affected too. |
| Prefix on `--annotation`, only when the prefix matches a file argument | Keeps most commands working, but the meaning of a manifest annotation would depend on which files are pushed. Adding a file named `com.example` silently turns a manifest annotation into a layer annotation. |
| **Key prefix with a reserved character**, `--annotation "$layer:hi.txt:key=value"` | Does not change commands in practice, but still overloads one flag with three targets and is hard to read in help text. |
| **`--file-annotation`** instead of `--layer-annotation` | Equally workable. "Layer" is the OCI term for what gets annotated and pairs with "config"; "file" names what the user types. A pushed directory also becomes a single layer. This proposal picks `--layer-annotation`; reviewers may prefer the other name. |
| One flag per target with a target argument, `--annotation-for hi.txt key=value` | Flags with two arguments do not fit Cobra or pflag. |

### Compatibility

- Every command that works today keeps its meaning. `--annotation` is unchanged on every command.
- The new flags exist only on `oras push` and `oras attach`, the commands that create layers from files and accept `--annotation-file`.
- The inline flags produce the same annotations, on the same descriptors, as the equivalent `--annotation-file`.

### Future Work

- Allowing the inline flags together with `--annotation-file`, with inline values overriding the file for the same target and key. This can be added later without changing the flag syntax.
- A warning when an `--annotation` key starts with the name of a file argument followed by `:`, to catch the mistake described in [#2031](https://github.com/oras-project/oras/issues/2031) and point to `--layer-annotation`.

## Implementation

If this proposal is accepted, [#2083](https://github.com/oras-project/oras/pull/2083) can be reworked, or the work tracked in new issues:

1. `--layer-annotation` and `--config-annotation` on `oras push` and `oras attach`, parsed in the `Packer` option so that `oras manifest index` does not get them. `--annotation` parsing is left as it is.
2. Help text and examples for both commands.
3. Unit tests for the parsing table above, duplicates within and across targets, an unmatched file, missing `=` or key, a file argument with a media type, a path with a colon, `-`, and the conflict with `--annotation-file`.
4. E2E tests for `oras push` and `oras attach` checking that the pushed annotations match those produced by the equivalent `--annotation-file`.
