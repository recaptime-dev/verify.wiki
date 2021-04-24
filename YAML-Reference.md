This documentation contains reference schema for YAML files used assource files for the API server and as parsing for the web UI (soon). This spec is currently work in progress and we'll document more of these soon.

## General Metadata

### `version`

**Type**: Number

**Suported versions**: `1`

### `name`

**Type**: String

**Description**: Screen name or its full/legal name of the Content Creator.
For publishers, use the legal company name. For communities, use the current full community name. Must be English-only.

### `about`

**Type**: String

**Description**: 72-character description about an entry. This will be used under the entry's friendly name in the web UI.

### `type`

**Type**: String

**Supported values**: `community` | `content-creator` | `publisher`

**Description**: Entry category types. The CI will validate if an entry is on correct place, otherwise API server deployments will be temporarily blocked.

## General reminders

* **[Follow best practices in editing YAML files.](https://getopentest.org/reference/yaml-primer.html)** TL;DR: Please, don't use tabs. Heavily document your changes with comments are fine, just make sure it's English-only.
* **Ensure you formatted them corectly.** Lint them with `yarn yaml-files:lint-[communities|creators|publishers]` and also magically format them all with `yarn yaml-files:prettify-[communities|creators|publishers]`.
