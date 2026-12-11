---
authors:
  - name: Chris Barnes
    github: clbarnes
    affiliation: German BioImaging e.V.
    role: Author
    date: "2026-11-30"
editors:
manual_status: D1
description: Locator steps for remote stores
date: "2026-11-30"
---

# RFC-17: Locator steps for remote stores

(rfcs:rfc17)=

```{toctree}
:hidden:
:maxdepth: 1
comments/index
```

Extend locator steps to allow access to remote storage.

## Overview

Zarr is designed for massive data so large that it cannot easily be moved or duplicated.
OME-Zarr depends on tying together many Zarr nodes and items from their metadata.
We should be able to refer to data without having to move or duplicate it.

RFC-8 introduces the Locator interface for addressing Zarr nodes or metadata items relative to the currently-open metadata document's prefix.
Here we define additional Locator Step types which allow the existing steps to reference items on other storage.

## Background

### Use cases

- Alice publishes raw data and hosts it on S3. Bob wants to publish labels for it without re-hosting the raw.
- Carol publishes an atlas for images to be registered to. David wants to register their data to that specific coordinate system, rather than one which happens to have the same dimension names and units.
- Erin publishes raw data with lossless downscales. Frank wants to use lossily-compressed downscales for fast browsing, while still pointing to the original as the base scale level.

### Terminology

**Native store**: the store originally opened by the client in their own application.
In OME-Zarr so far, all stores have been native.
This RFC proposes non-native stores (addressed by the new locator steps).

## Proposal

Add new Locator Step types representing Zarr stores.

These MUST occur in locator pipelines before any of the steps published in RFC-8.
Where no storage step is given, assume the same storage as the Zarr node whose metadata is currently being parsed.

These stores act as the root of a Zarr store.
Implementations MUST reject paths which traverse upwards beyond this root, even if it could be resolved:
e.g. given an HTTP store with the base URL `https://example.com/path/to/root`, a path step `..` MUST raise an error rather than returning `https://example.com/path/to`.

## Types

The configuration for the remote stores proposed here is largely inspired by the interface of [`object_store`](https://docs.rs/object_store/latest/object_store/aws/enum.AmazonS3ConfigKey.html)
(and by extension [`obstore`](https://developmentseed.org/obstore/latest/api/store/aws/#obstore.store.S3Config)),
a popular abstraction over local and remote object storage already usable across several Zarr implementations in several languages.

`object_store`-like stores omit configuration values which hold sensitive credentials,
and those which are used to configure the client behaviour.
These omissions are documented below.
They also add a `prefix` configuration key, which is used to restrict the extent to which paths within the store can ascend.
Implementations SHOULD provide a mechanism for supplying additional configuration outside of what's stored in the Zarr,
e.g. a callback which inspects a store's existing configuration and inserts appropriate credentials for certain endpoint/ bucket/ prefix combinations.
Where such out-of-band configuration is expected, implementations SHOULD use the key names from `object_store`.

### HTTP

HTTP steps MUST be the first step in a locator pipeline.

Implementors SHOULD NOT assume that an HTTP store opened in this way supports RFC-2518 WebDAV requests.
Note that this configuration is based on [`obspec_utils.AiohttpStore`](https://obspec-utils.readthedocs.io/en/latest/api/aiohttp/) rather than `object_store::HttpStore` because the latter assumes WebDAV support.

| key | requirement | value | description |
| --- | ----------- | ----- | ----------- |
| type | MUST | `"http"` | Type discriminator for HTTP(S) storage |
| url | MUST | string | Base URL of resource, which MUST have the `http` or `https` scheme, and MUST end with `/`. |

The following `obspec_utils.AiohttpStore` keys are omitted; implementations SHOULD provide a way to supply them out-of-band:

- Sensitive credentials: `headers`
- Client behaviour: `timeout`

### S3-like

AWS S3's HTTP API is a de-facto standard for object storage, implemented by Ceph Object Gateway, Cloudflare R2, RustFS, SeaweedFS, and many others.
S3-like steps MUST be the first step in a locator pipeline.

| key | requirement | value | description |
| --- | ----------- | ----- | ----------- |
| type | MUST | `"s3"` | Type discriminator for S3-like storage |
| bucket | MUST | string | Name of the bucket. |
| prefix | MAY | string | Prefix within the store; MUST end with `/`. |
| endpoint | MAY | string | Endpoint URL for S3-compatible services, which MUST have the `http` or `https` scheme. |
| region | MAY | string | Region in which the bucket is hosted, e.g. `"us-east-1"`. |
| virtual_hosted_style_request | MAY | boolean | If `true`, use virtual-hosted-style requests (`https://{bucket}.{endpoint}`) rather than path-style requests (`https://{endpoint}/{bucket}`). Default `false`. |
| skip_signature | MAY | boolean | If `true`, requests are not signed, e.g. for publicly-readable buckets. Default `false`. |
| s3_express | MAY | boolean | If `true`, the bucket is an S3 Express One Zone bucket. Default `false`. |
| request_payer | MAY | boolean | If `true`, the requester pays for the request (for "requester pays" buckets). Default `false`. |

The following `object_store` keys are omitted; implementations SHOULD provide a way to supply them out-of-band:

- Sensitive credentials: `access_key_id`, `secret_access_key`, `session_token`, `sse_customer_key_base64`
- Credential-provider configuration: `imdsv1_fallback`, `metadata_endpoint`, `container_credentials_relative_uri`, `container_credentials_full_uri`, `container_authorization_token_file`, `web_identity_token_file`, `role_arn`, `role_session_name`, `endpoint_url_sts`
- Client behaviour: `default_region`, `endpoint_url_s3`, `use_dualstack_endpoint`, `unsigned_payload`, `checksum_algorithm`, `copy_if_not_exists`, `conditional_put`, `disable_tagging`, `disable_bulk_delete`, `server_side_encryption`, `sse_kms_key_id`, `sse_bucket_key_enabled`, and all generic `ClientConfigKey` options (timeouts, proxies, user agent, etc.)

### Google Cloud Storage

Google Cloud Storage steps MUST be the first step in a locator pipeline.

| key | requirement | value | description |
| --- | ----------- | ----- | ----------- |
| type | MUST | `"gcs"` | Type discriminator for Google Cloud Storage |
| bucket | MUST | string | Name of the bucket. |
| prefix | MAY | string | Prefix within the store; MUST end with `/`. |
| base_url | MAY | string | Base URL of the GCS API, which MUST have the `http` or `https` scheme. If absent, `https://storage.googleapis.com` is used. |
| skip_signature | MAY | boolean | If `true`, requests are not signed, e.g. for publicly-readable buckets. Default `false`. |

These configuration values are based on those exposed by [`object_store`](https://docs.rs/object_store/latest/object_store/gcp/enum.GoogleConfigKey.html)
(and by extension [`obstore`](https://developmentseed.org/obstore/latest/api/store/gcs/#obstore.store.GCSConfig)),
without the `google_` prefix.

The following `object_store` keys are omitted; implementations SHOULD provide a way to supply them out-of-band:

- Sensitive credentials: `service_account_key`, `bearer_token`
- Credential-provider configuration: `service_account`, `application_credentials`
- Client behaviour: `disable_bulk_delete`, and all generic `ClientConfigKey` options (timeouts, proxies, user agent, etc.)

### Microsoft Azure Blob

Microsoft Azure Blob steps MUST be the first step in a locator pipeline.

| key | requirement | value | description |
| --- | ----------- | ----- | ----------- |
| type | MUST | `"azure"` | Type discriminator for Microsoft Azure Blob storage |
| account_name | MUST | string | Name of the storage account. |
| container_name | MUST | string | Name of the container within the storage account. |
| prefix | MAY | string | Prefix within the store; MUST end with `/`. |
| endpoint | MAY | string | Custom endpoint URL, which MUST have the `http` or `https` scheme. If absent, `https://{account_name}.blob.core.windows.net` is used. |
| use_fabric_endpoint | MAY | boolean | If `true`, use the Microsoft Fabric (OneLake) endpoint rather than the standard Azure Blob endpoint. Default `false`. |
| skip_signature | MAY | boolean | If `true`, requests are not signed, e.g. for publicly-readable containers. Default `false`. |

The following `object_store` keys are omitted; implementations SHOULD provide a way to supply them out-of-band:

- Sensitive credentials: `account_key`, `client_secret`, `sas_key`, `token`, `fabric_session_token`, `encryption_key`
- Credential-provider configuration: `client_id`, `tenant_id`, `authority_host`, `msi_endpoint`, `object_id`, `msi_resource_id`, `federated_token_file`, `use_azure_cli`, `credential_type`, `fabric_token_service_url`, `fabric_workload_host`, `fabric_cluster_identifier`
- Client behaviour: `use_emulator`, `disable_tagging`, and all generic `ClientConfigKey` options (timeouts, proxies, user agent, etc.)

### Zip

Zip steps parse a stored object as a zip file.

Multipart archives are not supported.

| key | requirement | value | description |
| --- | ----------- | ----- | ----------- |
| type | MUST | `"zip"` | Type discriminator for S3-like storage |
| path | MUST | string | Zarr path to a zip file to be treated as a store. |
| prefix | MAY | string | Prefix within the store; MUST end with `/`. |

The `path` is relative to the previous step if given, or the source node otherwise.

## Concerns

### Security

Referencing remote objects has privacy/ security implications (for example OpenAI's use of HDF5's remote referencing capability in their 2025 attack on HuggingFace [^hf-hack]).

OME-Zarr already contains references between files:
OME-Zarr readers already choose which files to read based on those references.

### Store + prefix associativity

Certain common Zarr stores are configured with some base path-like string (e.g. local file path or a URL), and optionally a root prefix below that;
specific prefixes and keys within the store are accessed by joining the base, the root prefix, and the prefix/key of interest.

These 3 components which are combined associatively: that is, these combinations resolve to the same location

| base URL | root prefix | zarr path |
| -------- | ----------- | --------- |
| `"https://example.com"` | `"/path_to_root"` | `"/top_level_group"` |
| `"https://example.com"` | `"/path_to_root/top_level_group"` | `"/"` |
| `"https://example.com/path_to_root"` | empty | `"/top_level_group"` |

When paths are allowed to traverse upwards, but are bounded by the store's root prefix, the choice of root prefix becomes important.
The root prefix used by storage locator steps is controlled by the data owner, who must choose it carefully, but can guarantee consistency so long as referenced data does not change (e.g. if it introduced metadata with paths traversing further upward).
Data owners MUST consider internal upward path references when choosing their stores' root prefixes and any paths relative to them.

However, the _native_ store configured by the application is not controlled by the data owner.
If a node `root/group/subgroup` contains a relative reference `../..` to its grandparent `root`,
then a native store with root prefix `root` and zarr path `root/group/subgroup` will be able to resolve the reference,
but a native store with root prefix `root/group/subgroup` and a zarr path `/` will not.

It is RECOMMENDED that applications open the native store with a meaningful root representing the highest level they are willing to allow paths traverse up to,
and then use the zarr path to descend down to the node of interest.

## Rejected ideas

### Filesystem

One of the most common Zarr stores, particularly for people starting to use the format, is the file system store;
notably absent from this proposal.

Everyone has their own file system.
Two clients on different machines could read a OME-Zarr metadata over HTTP and be instructed to open a filesystem store: what is the expected behaviour?
The only time a filesystem store is useful is when the native store is already a file system - in which case, a relative path could be used.
If the native store's root prefix does not allow the required amount of upward traversal,
a failure which can easily be fixed by the client is preferable to an unfettered reach into the host file system.

### Absolute paths

Absolute paths without an explicit store will resolve to different targets depending on how that store was opened.
If a storage step is explicitly defined, a relative path is equivalent to the absolute path.

### URL-only configuration

`object_store` (and other storage abstractions like PyArrow's filesystem interface, `opendal`, and `fsspec`, plus many Zarr implementations)
allow configuration of a store from a URL.
These largely use the URL scheme to determine the store type the URL path to determine the store root, and query parameters to accept arbitrary key-value configuration.
`fsspec` and [URL pipelines](https://github.com/jbms/url-pipeline) allow chaining of different stores.

However, there are a number of issues with this:

- Even "well-known" schemes like `s3://` are often not standardised
- Carrying store configuration as query parameters requires URL encoding
- Schemes may require stacking, e.g. an S3-like store with an HTTPS endpoint (url-pipeline uses `s3+https://`)
- fsspec/ url-pipeline -style URL concatenation is already handled by the locator pipeline itself
- It's more difficult to explicitly extend the set of supported stores

This does not preclude the creation of an extension which allows configuration of a store (or chain of them) using any of the single-string conventions above.

## Additional considerations

### Extensions

Some stores require authentication, for example HTTP Basic authentication or S3-like Access Key ID and Secret Access Key.
The above stores do not allow sensitive credentials to be stored in Zarr metadata.

Store locator steps added by extensions SHOULD NOT allow storage of sensitive credentials.

It is RECOMMENDED that extension store steps follow the `object_store` examples where possible.
An alternative source of inspiration could be [Apache OpenDAL™](https://opendal.apache.org/services/),
which supports even more services and can itself be used as an `object_store` backend.

### Duplicate stores and circular references

Data owners SHOULD avoid circular references, where a node references a node on store A, which references a node on store B, which references a node on store A.
Implementors SHOULD take care to abort such circular resolution.

Implementors MAY deduplicate stores where possible to allow for more efficient concurrency and caching,
and to reduce constant costs associated with opening stores.

### Consistency

References are not robust to mutations of the target data.
This is a relatively minor problem for internal references, where the data owner is in control of both sides of the link;
for remote references, this is less likely to be the case.

This is not a new problem: URLs are commonly used to link pages in the World Wide Web with no guarantee that the controller of the link target will permanently maintain the resource in that form at that location.
Data owners SHOULD document if the location or state of their data is not expected to be stable.

[^hf-hack]: <https://www.hdfgroup.org/2026/07/31/when-an-hdf5-file-points-outside-itself/>
