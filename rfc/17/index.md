---
authors:
  - name: Chris Barnes
    github: clbarnes
    affiliation: German BioImaging e.V.
    role: Author
    date: "2026-11-30"
editors:
manual_status: D1
description: Locator pipeline data structure
date: "2026-11-30"
---

# RFC-17: Locator pipeline data structure

(rfcs:rfc17)=

```{toctree}
:hidden:
:maxdepth: 1
comments/index
```

Define an extensible system for referencing metadata items, zarr nodes, and stored objects from OME-Zarr metadata.

## Overview

OME-Zarr is JSON metadata which refers to Zarr nodes.
These references vary in structure based on the context.
They have limitations, some intentional.
Use cases continue to evolve, especially with the proposed mechanisms for extension, and it would benefit implementors to define a single, extensible way to encode references.

## Background

## Proposal

Rather than packing all possible location information into a single type, or a union of types which may grow with extensions,
a reference should comprise a sequence of objects which can be chained together to meet different needs.
We provide a few basic building blocks here, which can later be extended.

The locator pipeline is a JSON array.
An empty array by default refers to the Zarr node or metadata document in which the locator is found (in current OME-Zarr usage, the `attributes` field of a `zarr.json` object on Zarr storage).

We define nodes which

- configure remote storage from which to retrieve other objects
- set the path of a Zarr node or stored object relative to either the current node's Zarr prefix, or the root prefix of a defined store
- define a subset of the Zarr node's metadata, the Zarr array, or stored object

These can then be chained together: cases pointing to local metadata do not need to define the store, and cases pointing to a local Zarr node do not need to define a locator like a metadata ID.

## Types

Locator steps have a string `type` field which acts as a type discriminator; they model an internally-tagged union.

### Store steps

These steps MUST be the first in a pipeline.
There are security considerations to configuring and accessing remote storage; data owners SHOULD consider that certain implementations may choose not to follow such locators.

Storage steps MUST NOT encode sensitive information such as non-public access credentials.
Where necessary, these MUST be passed out-of-band (e.g. with environment variables or client-side configuration).

Store steps MUST be followed by a path step.

#### HTTP(S)

| key | requirement | value | description |
| --- | ----------- | ----- | ----------- |
| type | MUST | `"http"` | Type discriminator for HTTP(S) storage |
| url | MUST | string | Base URL of resource, which MUST have the `http` or `https` scheme. |

#### Suggested extension stores

The Apache [object_store](https://docs.rs/object_store/latest/object_store/#available-objectstore-implementations) and [OpenDAL™](https://opendal.apache.org/) projects both abstract over many object storage backends and each have a single entry point for configuring them based on a set of defined key-value pairs.

There has been significant interest in packing Zarr hierarchies into single-file archives, such as zip files (see RFC-9).
An "adapter" zip store which could either be the first or second step could be used to access the contents of a zip file on local or remote storage.

File system stores are explicitly omitted here because such links are very brittle and represent a security concern.
If the reader of the locator is not on the same file system, the link is useless.
If the reader of the locator is on the same file system, they can use a relative link.

### Path steps

Paths MUST follow the semantics of Zarr storage, and MUST be relative.

If they are the first step in a pipeline, they are relative to the prefix associated with the current metadata document.
For metadata in the attributes of a Zarr node, this is equivalent to the node's path.
For metadata in a standalone JSON file, this would be equivalent to file's key up to the last `/`.

If they follow a store, they are relative to the root of the store.

Path steps' `type` does not describe _what_ should be found in the given location, only _how to find it_.
The distinction between a Zarr path and the key of a stored object is important because it determines whether the reader should look for a Zarr metadata file as a suffix to the path, or use the path as a key.

For example, a given Zarr node may be an array or a group;
a given object may be a JSON document, a CSV, or a JPEG image.
The locator's context should make clear what is required, e.g.

- If the field containing the locator should provide an affine array, a terminal Zarr path step pointing to a group would be invalid
- If the next step is a JSON Pointer, the path step SHOULD provide a Zarr node or a stored object with JSON-encoded data

#### Zarr

| key | requirement | value | description |
| --- | ----------- | ----- | ----------- |
| type | MUST | `"zarr"` | Type discriminator for a zarr node within a store |
| path | MAY | string, default `"."` | Relative path to a Zarr node. If preceded by a store, relative to the root and MUST NOT include `..`; if the first item, relative to the current node. |

#### Object

| key | requirement | value | description |
| --- | ----------- | ----- | ----------- |
| type | MUST | `"object"` | Type discriminator for a single object (file) |
| path | MUST | string | Relative path as above. |

#### Suggested extension paths

If it were useful to point to many paths at once, a `prefix` could be considered, or `glob`.

### Subset steps

#### JSON Pointer

JSON Pointers represent a unique and fairly intuitive way of uniquely describing a single item in a JSON document.

JSON Pointer steps following a Zarr node (including the implicit current Zarr node where the JSON Pointer step is first) MUST index into the `attributes` map of the Zarr node.
JSON Pointer steps following an object step MUST

- read the bytes of that object
- decode them into a string with UTF-8 encoding
- deserialise the string as a JSON object
- index into that JSON object

| key | requirement | value | description |
| --- | ----------- | ----- | ----------- |
| type | MUST | `"jsonpointer"` | Type discriminator for a JSON Pointer inside Zarr attributes / a JSON file |
| pointer | MUST | string | JSON Pointer |

#### ID

ID steps allow retrieval of an object from anywhere in a JSON document based on a string value in a field called `id` in that object.

Duplicate IDs in the same JSON document would be invalid, but still possible.
The JSON tree SHOULD be traversed in a deterministic order for this case.

- the traversal SHOULD be depth-first
- arrays SHOULD be iterated left to right
- object keys SHOULD be iterated in definition order

Where IDs are unstructured strings, data producers could use Hungarian notation to namespace IDs within a particular type (e.g. coordinate systems prefixed with `cs_`, coordinate transformations prefixed with `ct_`).

| key | requirement | value | description |
| --- | ----------- | ----- | ----------- |
| type | MUST | `"id"` | Type discriminator selecting an object in OME-Zarr metadata by some self-declared ID |
| id | MUST | string | e.g. a UUID, or an IRI |

#### Suggested extension subsets

- Array subsets would be useful, e.g. for storing 10 000 000 affine transformations in one Zarr array
- More involved JSON transformations like JSON Path or JMES Path may be of use
- Byte ranges of a stored object could be useful, especially in a wider zarr context
  - In this case, the distinction should be noted between byte counts (easy to do partial reads) and unicode code points/ UTF-8 characters (only available by parsing from the start of the object)
