---
authors:
  - name: Chris Barnes
    github: clbarnes
    affiliation: German BioImaging e.V.
    role: Author
    date: "2026-12-09"
editors:
manual_status: D1
description: Locator steps for foreign stores
date: "2026-11-30"
---

# RFC-14: Locator steps for foreign stores

(rfcs:rfc14)=

```{toctree}
:hidden:
:maxdepth: 1
```

Extend locator steps to allow access to foreign storage.

## Overview

Zarr is designed for massive data so large that it cannot easily be moved or duplicated.
OME-Zarr depends on tying together many Zarr nodes and items from their metadata.
We should be able to refer to data without having to move or duplicate it.

RFC-8 introduces the Locator interface for addressing Zarr nodes or metadata items
relative to the currently-open metadata document's prefix.
Here we define additional Locator Step types which allow the existing steps to reference items on other storage.

## Background

### Use cases

- Alice publishes raw data and hosts it on S3.
  Bob wants to publish labels for it without re-hosting the raw.
- Carol publishes an atlas for images to be registered to.
  David wants to register their data to that specific coordinate system,
  rather than one which happens to have the same dimension names and units.
- Erin publishes raw data with lossless downscales.
  Frank wants to use lossily-compressed downscales for fast browsing,
  while still pointing to the original as the base scale level.

### Terminology

**Native store**: the store originally opened by the client in their own application.
In OME-Zarr so far, all stores have been native.

**Foreign store**: a non-native store.

**Storage step**: a Locator Step representing a foreign store.

## Proposal

Add new Locator Step types representing Zarr stores.

Where used, these MUST occur in locator pipelines before any of the steps published in RFC-8.
Where no storage step is given,
assume the same storage as the Zarr node whose metadata is currently being parsed.

Resolving a storage step establishes a new store and sets the current location to its root.
Subsequent steps are resolved relative to that location.
Implementations MUST reject paths which traverse upwards beyond this root,
even if it could be resolved:
e.g. given an HTTP store with the base URL `https://example.com/path/to/root`,
a path step `..` MUST raise an error rather than returning `https://example.com/path/to`.

This RFC does not intend to define all stores OME-Zarr data may use.
Rather, it lays out a minimal set of stores already in common use,
and recommendations on how additional stores should be covered by extensions.

## Concerns

### Security

Referencing foreign objects has privacy/ security implications
(for example OpenAI's use of HDF5's remote referencing capability
in their [2025 attack on HuggingFace](https://www.hdfgroup.org/2026/07/31/when-an-hdf5-file-points-outside-itself/)).

OME-Zarr already contains references between files:
OME-Zarr readers already choose which files to read based on those references.

Data owners SHOULD NOT rely on "security by obscurity"
(e.g. a hard-to-guess, unlikely-to-scrape URL)
to conceal non-public data
as the location will be serialised in plain text in the OME-Zarr metadata.

Untrusted code SHOULD NOT be executed.

OME-Zarr readers MAY refuse to open foreign stores,
or to limit the number of "hops"
(e.g. data on store A tells you to open store B, where data tells you to open store C, ...)
and fail gracefully if this prevents proper reading or validation.

### Out-of-band configuration complexity

Inserting configuration into a storage step will be highly specific to applications, languages, and implementations.

Unfortunately, it is also inescapable:
in order to support non-public remote stores,
we must be able to supply credentials
and we must not store those credentials in OME-Zarr metadata.

[JSON Schema](https://json-schema.org/draft/2020-12/json-schema-core.html#section-9.1.2)
and [JSON-LD](https://www.w3.org/TR/json-ld11-api/#remote-document-and-context-retrieval)
are both cases where foreign assets are identified by some configuration (an IRI)
which is not necessarily sufficient to dereference the content of that object.
Libraries implementing custom dereferencing for these libraries may indicate strategies for storage step configuration.

### Associativity of store + root prefix + path

Certain common Zarr stores are configured with some base path-like string (e.g. local file path or a URL),
and optionally a root prefix below that;
specific prefixes and keys within the store are accessed by joining the base, the root prefix, and the prefix/key of interest.

These three components combine associatively:
the following combinations resolve to the same location.

| base URL | root prefix | zarr path |
| -------- | ----------- | --------- |
| `"https://example.com/"` | `"path_to_root/"` | `"/top_level_group"` |
| `"https://example.com/"` | `"path_to_root/top_level_group/"` | `"/"` |
| `"https://example.com/path_to_root/"` | omitted | `"/top_level_group"` |

When paths are allowed to traverse upwards, but are bounded by the store's root prefix,
the choice of root prefix becomes important.
The root prefix used by storage locator steps is controlled by the data owner,
who must choose it carefully,
but can guarantee consistency so long as referenced data does not change
(e.g. if it introduced metadata with paths traversing further upward).
Data owners MUST consider internal upward path references
when choosing their stores' root prefixes and any paths relative to them.

However, the _native_ store configured by the application is not controlled by the data owner.
If a node `/root/group/subgroup` contains a relative reference `../..` to its grandparent node `/root`,
then a native store with root prefix `root/` and zarr path `/root/group/subgroup` will be able to resolve the reference,
but a native store with root prefix `root/group/subgroup/` and a zarr path `/` will not.

It is RECOMMENDED that applications open the native store with a meaningful root
representing the highest level they are willing to allow paths to traverse up to,
and then use the zarr path to descend down to the node of interest.

### Specifying stores

Zarr itself has steered away from specifying stores and their behaviour;
the only store referenced in the [v3 specification](https://zarr-specs.readthedocs.io/en/stable/v3/stores/index.html) is the file system store.
The [Zarr extensions registry](https://github.com/zarr-developers/zarr-extensions), as it describes Zarr metadata,
also does not contain any references to stores.
As such, there is no normative reference for OME-Zarr to follow when specifying storage steps.

We recommend that OME-Zarr follow prior art when specifying storage configuration (e.g. `object_store` and OpenDAL).

## New locator step types

Storage steps MAY require client-specific settings (timeouts, retries),
sensitive credentials (username, password), or both.
Therefore, implementations SHOULD provide a mechanism for supplying additional configuration
outside of what's stored in the Zarr,
e.g. a callback which inspects a storage step's existing configuration
and inserts appropriate additional values at runtime (not to be serialised).

### HTTP

HTTP steps MUST be the first step in a locator pipeline.

Servers accessed through HTTP storage steps MUST support
[HTTP GET](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.3.1) requests for individual keys.
The server SHOULD support [HTTP HEAD](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.3.2) requests
and SHOULD support [HTTP Range requests](https://www.rfc-editor.org/rfc/rfc9110.html#section-14)
including [suffix ranges](https://www.rfc-editor.org/rfc/rfc9110.html#section-14.1.2).
Implementors SHOULD NOT assume that an HTTP store opened in this way supports [WebDAV](https://www.rfc-editor.org/info/rfc4918/) requests.

| key | requirement | value | description |
| --- | ----------- | ----- | ----------- |
| type | MUST | `"http"` | Type discriminator for HTTP(S) storage |
| url | MUST | string | Base URL of resource, which MUST have the `http` or `https` scheme, and MUST end with `/`. |

Locator paths with `..` components which traverse above the base URL MUST be rejected.

Implementations SHOULD provide a method to apply out-of-band configuration to HTTP stores:

- `headers` as a set of key-value pairs of strings

<!-- TODO: Headers? Query parameters? -->

### ZIP

ZIP steps parse a stored object as a ZIP file.

ZIP archives used as foreign stores MUST NOT be multipart.
It is RECOMMENDED that ZIP archives use the "stored" (uncompressed) format.

| key | requirement | value | description |
| --- | ----------- | ----- | ----------- |
| type | MUST | `"zip"` | Type discriminator for ZIP storage |
| path | MUST | string | Zarr path to a ZIP file to be treated as a store. |
| root_prefix | MAY | string, default `""` | Prefix prepended to key access within the store. |

The `path` is relative to the previous step if given, or the source node otherwise.

The `root_prefix` follows the same rules as [Zarr v3 storage prefixes](https://zarr-specs.readthedocs.io/en/stable/v3/core/index.html):
it MUST be one of

- omitted (defaults to `""`)
- the empty string `""`
- a [Zarr v3 storage prefix](https://zarr-specs.readthedocs.io/en/stable/v3/core/index.html)
  - MUST only have characters and sequences applicable to Zarr storage keys
  - MUST NOT start with `/`
  - MUST end with `/`

## Suggested storage steps for extensions

### General principles

Extensions SHOULD discourage storing sensitive credentials or configuring client behaviour in OME-Zarr metadata
(ideally by providing no way to do so).
Where out-of-band configuration may be required,
extensions SHOULD document the configuration keys and types.

For example, an S3 client may need an access key ID and secret access key.
Such an extension could state

> Where access key ID and secret access key are required,
> implementations SHOULD use the keys `access_key_id` and `secret_access_key` in a configuration file,
> or environment variables called `MYAPPLICATION_ACCESS_KEY_ID` and `MYAPPLICATION_SECRET_ACCESS_KEY`.

Extension authors SHOULD look to existing cross-platform object storage abstractions
such as [`object_store`](https://docs.rs/object_store/latest/object_store/index.html#available-objectstore-implementations)/[`obstore`](https://developmentseed.org/obstore/latest/api/store/)
and [Apache OpenDAL™](https://opendal.apache.org/services/)
to determine necessary configuration values.

It is RECOMMENDED that, where not implicit in other configuration,
storage steps provide an optional `root_prefix` configuration key (defaulting to the empty string).
The value is a string following the rules of [zarr v3 storage prefixes](https://zarr-specs.readthedocs.io/en/v3.1.0/v3/core/index.html), e.g. `foo/bar/`.
This is prepended to every key accessed in the store.
See the [ZIP storage step](#zip) for an example.

Setting a non-empty `root_prefix` differs from navigating to the same location with a subsequent path step.
Paths which traverse the `root_prefix` MUST be rejected.

Some object storage providers allow some amount of configuration through a single string.
For example, some AWS S3 clients support URLs like `s3://{bucket}/{key}`.
These magic strings are often non-standard and do not allow access to all needed configuration values;
it is therefore RECOMMENDED that extension authors prefer explicit key-value pairs where possible.

### Common object storage providers

- [Amazon Web Services S3](https://aws.amazon.com/s3/)
  (and S3-compatible providers like [Cloudflare R2](https://developers.cloudflare.com/r2/),
  [SeaweedFS](https://github.com/seaweedfs/seaweedfs),
  [Ceph Object Gateway](https://docs.ceph.com/en/latest/radosgw/))
  is a de facto standard for object storage over HTTP
- [Google Cloud Storage](https://cloud.google.com/storage)
- [Microsoft Azure Blob](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction)

### Storage adapters

- [Icechunk](https://icechunk.io) wraps an object store in a transactional storage engine
- [OCDBT](https://google.github.io/tensorstore/kvstore/ocdbt/index.html#concepts) is conceptually similar to Icechunk

## Rejected ideas

### Filesystem

One of the most common Zarr stores, particularly for people starting to use the format, is the file system store;
notably absent from this proposal.

Everyone has their own file system.
Two clients on different machines could read the same OME-Zarr metadata over HTTP
and be instructed to open a filesystem store.
What is the expected behaviour?
The only time a filesystem store is useful is when the native store is already a file system -
in which case, a relative path could be used.
If the native store's root prefix does not allow the required amount of upward traversal,
a failure which can easily be fixed by the client is preferable to an unfettered reach into the host file system.

### Inclusion of additional object stores

An earlier draft included `object_store`-like configuration for AWS, Google Cloud, and Azure stores.
The current proposal drops them in favour of strong guidelines for community-developed extensions.
This is because each has a wide array of possible configuration values,
and each should be discussed more thoroughly than as sidebars within this RFC.

Here we focus on the concepts of foreign storage to lay the groundwork for those extensions.

### Absolute paths

Absolute paths without an explicit store will resolve to different targets depending on how that store was opened.
If a storage step is explicitly defined, a relative path is equivalent to the absolute path.

### URL-only configuration

`object_store` (and other storage abstractions like
[PyArrow's filesystem interface](https://arrow.apache.org/docs/python/filesystems.html),
`opendal`, and [`fsspec`](https://filesystem-spec.readthedocs.io/en/latest/),
plus many Zarr implementations)
allow configuration of a store from a URL.
These generally use the URL scheme to determine the store type,
the URL path to determine the store root,
and query parameters to accept arbitrary key-value configuration.
`fsspec` and [URL pipelines](https://github.com/jbms/url-pipeline) allow chaining of different stores.

However, there are a number of issues with this:

- Even "well-known" schemes like `s3://` are often not standardised
- Schemes may require stacking, which is even less standardised
  e.g. an S3-like store with an HTTPS endpoint (url-pipeline uses `s3+https://`)
- Carrying store configuration as query parameters requires URL encoding
- fsspec/ url-pipeline -style URL concatenation is already handled by the locator pipeline itself
- It's more difficult to explicitly extend the set of supported stores

### Alternatives to native/ foreign nomenclature

Discussions around this proposal and drafts of it have used local/ remote naming, among other schemes.
Native/ foreign is used here because

- the native store may not be local (the client's entry point may be an HTTP or other store)
- the foreign store specified by a storage step may not be remote (e.g. a ZIP store on local storage)

Here, "native" encapsulates "as defined by the configuration you own",
with "foreign" representing "defined by some other party".

We also considered

- entry / ???
- initial / ???
- primary / secondary

## Additional considerations

### Duplicate stores and circular references

Data owners SHOULD avoid circular references,
where Node A on Store A references Node B on store B,
which references Node A on store A.
Implementors SHOULD take care to abort such circular resolution.

Implementors SHOULD deduplicate stores where possible to allow for more efficient concurrency and caching,
and to reduce constant costs associated with opening stores.

### Consistency

References are not robust to mutations of the target data.
This is a relatively minor problem for internal references,
where the data owner is in control of both sides of the link;
for remote references, this is less likely to be the case.

This is not a new problem:
file system symlinks routinely get broken,
and URLs commonly used to link pages in the World Wide Web provide no guarantee
that the controller of the link target will permanently maintain the resource in that form at that location.
Data owners SHOULD document if the location or state of their data is not expected to be stable.

## References

- Related issues
  - <https://github.com/ome/ngff/issues/689>
  - <https://github.com/ome/ngff/issues/383>
  - <https://github.com/ome/ngff/issues/144>
  - <https://github.com/ome/ngff/issues/13>
- [Apache OpenDAL](https://opendal.apache.org/)
- [`object_store`](https://docs.rs/object_store/latest/object_store/)
- [jbms/url-pipeline](https://github.com/jbms/url-pipeline)
- [fsspec URL chaining](https://filesystem-spec.readthedocs.io/en/latest/features.html#url-chaining)
