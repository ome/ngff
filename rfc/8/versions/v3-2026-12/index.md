# v3 -- RFC-8: Collections and Extensibility
(rfcs:rfc8:version3)=

Extending OME-Zarr with new metadata types, references, and collections

## Status

This is revision 3 of RFC-8, prepared after revision 2.
At the time of this snapshot, the RFC was in state R1 (under review).

| Role | Name | GitHub Handle | Institution | Date |
| ---- | ---- | ------------- | ----------- | ---- |
| Co-author | Norman Rzepka | [normanrz](https://github.com/normanrz) | scalable minds | 2024-11-20 |
| Co-author | Eric Perlman | [perlman](https://github.com/perlman) | Yikes LLC | 2024-11-20 |
| Co-author | Joel Lüthi | [jluethi](https://github.com/jluethi) | BioVisionCenter Zurich | 2024-11-20 |
| Co-author | Lorenzo Cerrone | [lorenzocerrone](https://github.com/lorenzocerrone) | BioVisionCenter Zurich | 2024-11-20 |
| Contributor | Christian Tischer | [tischi](https://github.com/tischi) | EMBL | 2025-02-01 |
| Contributor | Matthew Hartley | [matthewh-ebi](https://github.com/matthewh-ebi) | EMBL-EBI | 2025-05-05 |
| Co-author | Johannes Soltwedel | [jo-mueller](https://github.com/jo-mueller) | German BioImaging e.V. | 2025-10-28 |
| Co-author | Damien Goutte-Gattat | [gouttegd](https://github.com/gouttegd) | German BioImaging e.V. | 2026-10-22 |
| Co-author | Draga Doncila Pop | [DragaDoncila](https://github.com/DragaDoncila) | Image Cooperative | 2026-11-10 |
| Co-author | Juan Nunez-Iglesias | [jni](https://github.com/jni) | Image Cooperative | 2026-11-10 |

## Overview

<!--
The RFC begins with a brief overview.
This section should be one or two paragraphs that just explains what the goal of this RFC is going to be, but without diving too deeply into the "why", "why now", "how", etc.
Ensure anyone opening the document will form a clear understanding of the RFCs intent from reading this paragraph(s).

-->

This proposal introduces a general extensibility mechanism for OME-Zarr metadata.
It defines a common Node interface, a system for referencing nodes by path, and an extension scheme that allows OME-Zarr to be extended with new node types and metadata while maintaining interoperability.

The mechanism also provides a general way to represent collections: groups of images and other data objects that can be nested, referenced, and enriched with additional metadata.
Existing concepts such as multiscales, labels, HCS layouts, and coordinate transformations can be represented within this framework, while future extensions can introduce additional data types and use cases.

This proposal does not aim to define all possible extensions or metadata types.
Instead, it establishes the building blocks and extension points through which OME-Zarr can evolve in a controlled and interoperable manner.

## Background

Scientific imaging increasingly involves collections of related data rather than isolated images.
A single experiment may produce multiple images of the same sample, images acquired with different modalities or from different views, derived images such as segmentations and prediction maps, and additional data such as tables or meshes.
These data may have relationships that are important for interpreting them: they may share a coordinate space, originate from the same acquisition, represent different stages of a processing workflow, or need to be visualized together.

OME-Zarr already provides mechanisms for several of these use cases.
For example, labels can be associated with images, high-content screening data can be organized into plates and wells, and RFC-5 provides coordinate systems and transformations for relating images in a common coordinate space.
The bioformats2raw.layout metadata provides another way of organizing series of images.
However, these mechanisms have developed around individual use cases and consequently provide different structures and conventions for representing related data.

At the same time, applications have developed their own metadata formats for grouping images and describing their relationships.
Viewers such as Webknossos, Neuroglancer, MoBIE and OMERO.figure can display multiple images together and have developed JSON-based metadata to describe those collections, including path references, coordinate transformations and rendering settings.
Workflow systems may need to associate input images with derived outputs without modifying the original data.
Archives need to describe collections of images during both deposition and subsequent access.
Similar needs arise for gallery and grid views, correlative imaging, and images published at remote locations.

This fragmentation makes it difficult to exchange collections of scientific data between tools.
Users may need to maintain tool-specific metadata for the same underlying relationships, while archives and other data providers may need to produce multiple representations of the same collection for different consumers.
A general mechanism for describing related objects would allow these use cases to be represented consistently while leaving application-specific metadata to the applications that need it.

Extensibility is important because the range of scientific data and workflows cannot be anticipated in a single specification.
In addition to images and segmentations, workflows may produce prediction maps, tables, meshes and other derived data.
Similarly, different applications may need to attach metadata describing rendering state, processing context, or other relationships between objects.
Rather than defining a separate top-level mechanism for every new use case, OME-Zarr should provide well-defined extension points through which new node types and metadata can be introduced while maintaining interoperability.

Several existing standards could potentially be used to represent such collections.
For example, Research Object Crate (RO-Crate) provides a general mechanism for describing collections of research artifacts and their relationships, while JSON-LD provides standardized mechanisms for types, identifiers and extensibility.
These approaches provide useful capabilities, but they also introduce requirements and complexity that are not well matched to the requirements of OME-Zarr.
In particular, path-based references to Zarr and JSON metadata, including relative paths and different path types, are central to this proposal.
A purpose-built mechanism can retain the human-readable and storage-oriented characteristics of OME-Zarr while providing the extensibility needed by its users.

The goal of this proposal is therefore not simply to introduce another collection format.
It is to provide a common and extensible foundation for representing OME-Zarr objects and their relationships.
Collections are an important application of this foundation: they allow images and other objects to be grouped, nested, referenced by locator, and enriched with additional metadata.
The same mechanism can also provide a path for incorporating existing OME-Zarr structures and future data types into a more consistent framework.

## Proposal

The following sections describe the proposed metadata framework in detail.
They define the building blocks, the abstract structure, and the node types and coordinate transformations in order.
Each section includes schemas and small illustrative examples intended to explain the structure and relationships between the different components.

The examples in these sections are deliberately minimal and focus on illustrating individual aspects of the proposal, e.g.:


```jsonc
{
    "ome": {
        "version": "0.x",
        "content": {
            "type": "multiscale",
            "id": "000001",
            "name": "our_first_example",
            "data": [
              {
                "name": "s0",
                "ref": {"steps": [{"type": "zarr", "path": "./s0"}]}
              }
            ]
        }
    }
}
```

More complete examples showing how these components can be combined to support the use cases described in the Background are provided later in the document.

(rfcs:rfc8:v3:glossary)= (rfcs:rfc8:v3:terminology)=
### Glossary

This RFC uses the following terms.
The glossary is non-normative; the linked sections define the rules for each term.

<dl>
<dt>Object</dt>
<dd>

A JSON object, i.e. an unordered set of key-value pairs (also called a dictionary or map).

</dd>
<dt>Field</dt>
<dd>

A key-value pair of an object.
The field name is the key; the field value is the value.

</dd>
<dt>Interface</dt>
<dd>

A role an object plays in the document, plus the fields that every object in that role has.
A field is typed by an interface and accepts any object that conforms to it.
Examples are <code>Node</code>, <code>Trait</code>, <code>Axis</code>, <code>Coordinate Transformation</code>, <code>Locator</code> and <code>Locator Step</code>.

</dd>
<dt>Type</dt>
<dd>

One concrete variant of an interface, named by the value of its <code>type</code> field (elsewhere also called a type discriminator or internal type tag).
The type decides which further fields exist and what they mean.
For example, <code>collection</code> and <code>multiscale</code> are types of <code>Node</code>, <code>space</code> is a type of <code>Axis</code>, <code>affine</code> is a type of <code>Coordinate Transformation</code> and <code>zarr</code> is a type of <code>Locator Step</code>.

</dd>
<dt>Metadata document</dt>
<dd>

A JSON document that holds OME-Zarr metadata under its <code>ome</code> key: either the <code>zarr.json</code> of a Zarr group or a standalone <code>.json</code> file.
See <a href="#rfcs-rfc8-v3-metadata-storage">Metadata storage</a>.

</dd>
<dt>OME-Zarr envelope</dt>
<dd>

The object stored under the <code>ome</code> key of a metadata document.
It holds the document-level fields <code>version</code>, <code>extension_manifest</code> and <code>traits</code>, and one node in its <code>content</code> field.
See <a href="#rfcs-rfc8-v3-ome-zarr-envelope">OME-Zarr envelope</a>.

</dd>
<dt>Content node</dt>
<dd>

The node stored in the <code>content</code> field of an OME-Zarr envelope.
It is always a node definition.

</dd>
<dt>Declaration</dt>
<dd>

The one place where a referenceable object, such as a node or a coordinate system, is defined with its <code>type</code>, <code>id</code> and other fields.
See <a href="#rfcs-rfc8-v3-declaration-interface"><code>Declaration</code> interface</a>.

</dd>
<dt>ID</dt>
<dd>

The value of the <code>id</code> field of a declaration.
It identifies the object within its metadata document and is meant to stay stable when the object is renamed or moved.
See <a href="#rfcs-rfc8-v3-ids">IDs</a>.

</dd>
<dt>Node</dt>
<dd>

An object that represents an image, a group of images or other data, and that can be nested in a collection or located from another document.
This RFC defines two node types: <code>collection</code> and <code>multiscale</code>. See <a href="#rfcs-rfc8-v3-abstract-structure-node"><code>Node</code> interface</a>.

</dd>
<dt>Collection</dt>
<dd>

A node of type <code>collection</code>. It groups other nodes in its <code>nodes</code> field.
Collections can be nested.
See <a href="#rfcs-rfc8-v3-collection-node"><code>collection</code> Node type</a>.

</dd>
<dt>Multiscale</dt>
<dd>

A node of type <code>multiscale</code>. It represents a multiscale image and stores its resolution levels as multiscale array objects in its <code>data</code> field.
See <a href="#rfcs-rfc8-v3-multiscale-node"><code>multiscale</code> Node type</a>.

</dd>
<dt>Multiscale array object</dt>
<dd>

One resolution level of a multiscale, stored in its <code>data</code> field.
It locates a Zarr array and is not a node.
See <a href="#rfcs-rfc8-v3-array-node">Multiscale Array (resolution level)</a>.

</dd>
<dt>Node definition</dt>
<dd>

A node that stores the node itself, i.e. the fields of the <code>Node</code> interface and the body fields of its node type.
See <a href="#rfcs-rfc8-v3-node-references">Node definitions and node references</a>.

</dd>
<dt>Node reference</dt>
<dd>

A node that points to a node defined elsewhere, using a locator in its <code>ref</code> field.
It has none of the body fields of its node type.
See <a href="#rfcs-rfc8-v3-node-references">Node definitions and node references</a>.

</dd>
<dt>Locator</dt>
<dd>

An object whose <code>steps</code> field holds an ordered list of locator steps.
It locates a declaration, e.g. a node or a coordinate system, in the same or another metadata document, or a Zarr array.
A field whose value is a locator is called a locator field.
See <a href="#rfcs-rfc8-v3-locator-interface"><code>Locator</code> interface</a>.

</dd>
<dt>Locator step</dt>
<dd>

One element of a locator's <code>steps</code>. Each step resolves relative to the result of the previous one, e.g. a <code>zarr</code> step opens a Zarr node and an <code>id</code> step selects a declaration by its ID. See <a href="#rfcs-rfc8-v3-locator-step-interface"><code>Locator Step</code> interface</a>.

</dd>
<dt>Trait</dt>
<dd>

A typed object in the <code>traits</code> field of a node or of the OME-Zarr envelope.
The node type defines the structure of a node; traits define its function, e.g. that a collection is a plate or a scene.
A node can carry any number of traits.
See <a href="#rfcs-rfc8-v3-abstract-structure-traits"><code>Trait</code> interface</a>.

</dd>
<dt>Coordinate system</dt>
<dd>

A declaration of type <code>coordinate_system</code> that names a set of axes, as defined in RFC-5.
See <a href="#rfcs-rfc8-v3-coordinate-system"><code>coordinate_system</code> Declaration type</a>.

</dd>
<dt>Scene</dt>
<dd>

The built-in <code>scene</code> trait.
It holds coordinate systems and transformations, e.g. those that relate the nodes of a collection to each other.
It can be used on a collection or in the OME-Zarr envelope.
See <a href="#rfcs-rfc8-v3-scene-trait"><code>scene</code> Trait type</a>.

</dd>
<dt>Extension</dt>
<dd>

A set of custom types defined outside this specification and identified by a unique ID, preferably a URI. See <a href="#rfcs-rfc8-v3-extensions">Extensions</a>.

</dd>
<dt>Extension point</dt>
<dd>

A <code>type</code> field whose allowed values extensions can extend with custom types, e.g. the <code>type</code> of a node or a trait.
Readers that do not know a custom type still know the fields that the interface of the object defines.
See <a href="#rfcs-rfc8-v3-extension-points">Extension points</a>.

</dd>
<dt>Extension manifest</dt>
<dd>

The list of extensions used in a metadata document, stored in the <code>extension_manifest</code> field of the OME-Zarr envelope.
See <a href="#rfcs-rfc8-v3-extension-manifest">Extension manifest</a>.

</dd>
<dt>Built-in type</dt>
<dd>

A type defined by the OME-Zarr specification and identified by a keyword, e.g. <code>multiscale</code>. See <a href="#rfcs-rfc8-v3-type-tiers">Type tiers</a>.

</dd>
<dt>Custom type</dt>
<dd>

A type defined by an extension and identified by a name built from the extension's ID and a local name, e.g. <code>https://example.org/my-ngff-extension#non_linear_transform</code>. See <a href="#rfcs-rfc8-v3-custom-type-names">how custom types are named</a>.

</dd>
<dt>Type tier</dt>
<dd>

How strongly implementations are expected to support a built-in type: core types are required, recommended types are recommended and optional types are optional.
Custom types start as optional.
See <a href="#rfcs-rfc8-v3-type-tiers">Type tiers</a>.

</dd>
</dl>

Interfaces can build on each other.
For example, nodes and coordinate systems both conform to the [`Declaration` interface](#declaration-interface) (`type` and `id`), and the [`Downsampling Transformation` interface](#downsampling-transformation-interface) is derived from the [`Coordinate Transformation` interface](#coordinate-transformation-interface).

Each interface section states whether its `type` field is an extension point.
Sections that define a type are titled by the value of its `type` field followed by the interface it belongs to, e.g. "`multiscale` Node type".

All keys and `type` values defined by this RFC follow the snake_case naming rules of [RFC-15](../../../15/index.md).
IDs of declarations follow the [ID rules](#ids) instead.
Keys and types defined by extensions are not covered by these rules, but RFC-15 recommends that extensions follow the same style (see [Naming](#naming)).

### Features deferred to subsequent sub-RFC

This RFC will defer the definition of some features to forthcoming sub-RFCs.
In doing so, we aim to help reviewers focus on providing feedback on the core building blocks being defined in this RFC. In parallel to the review of RFC-8, we will author sub-RFCs for each deferred feature that propose how they will be expressed using the core RFC-8 building blocks defined in this document.
As we iterate on the design of RFC-8, we will update the sub-RFCs.
All deferred features will be proposed and evaluated via the RFC process before the v1.0 specification is released.

The following features are being deferred to sub-RFCs:

| Topic | Scope |
|---|---|
| **HCS** | Plate and well traits |
| **Labels** | Label image traits and per-label properties |
| **bioformats2raw and OME-XML** | Series layout and the OME/METADATA.ome.xml mapping |
| **Absolute and remote references** | Absolute paths and URLs, authentication and security |
| **Legacy multiscales** | A `legacy_multiscale` node type for unchanged 0.5 and 0.6 images |
| **Singlescale images** | A node type for images with a single resolution level |

### Building blocks

The building blocks define how objects are represented using locators and declarations.

(rfcs:rfc8:v3:locator-interface)=
#### `Locator` interface

This new interface replaces the paths defined in the previous versions of the OME-Zarr specification.
Locators locate declarations, e.g. [nodes](#node-interface) and coordinate systems, in the same metadata document or in another one, as well as the Zarr arrays of [multiscale array objects](#multiscale-array-resolution-level).
A locator is stored in the `ref` field of a node reference or a multiscale array object, or directly as the value of a field that references a declaration, such as the `input` and `output` of a coordinate transformation.
Locators may also be present in extension-defined traits and types.
A field whose value is a locator is called a locator field.
Extensions that define locator fields SHOULD name them `ref`; context-specific names, such as the `input` and `output` of a coordinate transformation, MAY be used where they make the field's role clearer.
A body field of a node type MUST NOT be named `ref` (see [Node definitions and node references](#node-definitions-and-node-references)), so a locator field there needs another name.
See [Locators and URL pipelines](#locators-and-url-pipelines) for prior art.

The value of a locator field is a locator: an object whose `steps` field holds an ordered, non-empty array of locator steps.
The steps form a pipeline: each step resolves relative to the result of the previous step.
The first step resolves relative to the metadata document that contains the locator field.

(rfcs:rfc8:v3:locator-interface-example)=
##### Example

From our first example, this is the lowest level type used to build up the definition of an image.
It locates the Zarr array at the relative path `./s0`:

```jsonc
    "ref": {"steps": [{"type": "zarr", "path": "./s0"}]}
```

More examples:

```jsonc
// a node stored in another Zarr group
"ref": {"steps": [{"type": "zarr", "path": "./raw"}]}
// a node stored in a standalone JSON file
"ref": {"steps": [{"type": "relative", "path": "./labels.json"}, {"type": "json"}]}
// a declaration in another document
"ref": {"steps": [{"type": "zarr", "path": "./raw"}, {"type": "id", "id": "000005"}]}
// a declaration in the current document
"ref": {"steps": [{"type": "id", "id": "000002"}]}
```

(rfcs:rfc8:v3:locator-interface-schema)=
##### Schema

A locator MUST be an object with the following field:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"steps"` | array | yes | Value MUST be a non-empty array of [`Locator Step`](#locator-step-interface) objects. |

The steps are resolved in order, as described in [Field: `type`](#rfcs:rfc8:v3:locator-step-interface-field-type) of the `Locator Step` interface.

Each step is applied to the result of the previous step, or, for the first step, to the location and metadata document that contain the locator, and produces a result of its own.
A locator locates the result of its last step; if that result is a metadata document, the locator locates its [content node](#ome-zarr-envelope).
With the step types defined by this RFC, the result can also be a Zarr array or a declaration selected by an `id` step.
A `relative` step only produces a location.
None of the locator fields defined by this RFC accept a locator whose last step is a `relative` step, but extensions MAY define locator fields that do.
Custom step types MAY produce other results, e.g. a Parquet table or an object selected by a JSONPath expression (see [Field: `type`](#rfcs:rfc8:v3:locator-step-interface-field-type)).
A locator that references a declaration in the same metadata document SHOULD consist of a single `id` step.
For example, `{"steps": [{"type": "zarr", "path": "./raw"}]}` locates the content node of the Zarr group `./raw`.

Wherever a locator references a declaration, e.g. in the `input` and `output` fields of coordinate transformations, the field that holds the locator defines which `type`s the declaration MAY have.
Implementations MUST report an error if the `type` of the located declaration is not allowed by that field.

(rfcs:rfc8:v3:locator-interface-resolution)=
##### Locator resolution

Resolving a [node reference](#node-definitions-and-node-references) means loading the document its `ref` locates and selecting the located node, i.e. the content node of that document or the node selected by its final step, e.g. an `id` step, and, if that node contains node references, resolving those in turn.
If the located node is itself a node reference, it is resolved in the same way (see [Resolution](#rfcs:rfc8:v3:node-references-resolution) of node references).
Resolving node references MUST NOT form a cycle: the `ref` of a node reference MUST NOT locate a node that contains that node reference, e.g. its enclosing collection, either directly or through a chain of other node references.
Implementations MUST detect cycles and MUST stop resolving and report an error when they encounter one.

This rule applies to the `ref` fields of node references.
Locators in other fields, e.g. the `input` and `output` of coordinate transformations, only locate the referenced object and MAY point back to an enclosing node, e.g. the `input` of a coordinate transformation of a multiscale, which locates that multiscale.

(rfcs:rfc8:v3:locator-step-interface)=
#### `Locator Step` interface

A locator step is one element of the `steps` array of a [locator](#locator-interface).

(rfcs:rfc8:v3:locator-step-interface-schema)=
##### Schema

Each locator step MUST have the following field:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be a valid locator step type. See below. |

Additional fields of a locator step are defined by its `type`.

The `type` field of a `Locator Step` is an extension point.
For detail on how to extend the `type` field with new values, see [Extensions](#extensions).

(rfcs:rfc8:v3:locator-step-interface-field-type)=
##### Field: `type`

The `type` field of a locator step defines how the step is resolved and which other fields the step has.
This RFC defines four locator step types:

| Step type | Fields | Description |
| - | - | - |
| `"relative"` | `path` (required) | Moves to the location at the relative `path` from the current location. |
| `"zarr"` | `path` (optional) | Opens the Zarr node at `path` below the current Zarr group, or at the current location if `path` is absent. |
| `"json"` | – | Reads the current location as a standalone JSON document. |
| `"id"` | `id` (required) | Selects the declaration with the given `id` in the current metadata document. |

Steps are resolved as follows:

- The current location is initially the location of the metadata document that contains the locator field, i.e. the Zarr group whose `zarr.json` contains it, or the directory of the standalone JSON file that contains it.
  The current metadata document is initially that document.
- A `relative` step changes the current location.
  It does not read any data.
- A `zarr` step opens a Zarr node and makes it the current location.
  If `path` is present, the current location MUST be a Zarr group and every level along `path` MUST be a Zarr node with a `zarr.json`.
  Implementations MUST append `zarr.json` to the location to access the metadata of the Zarr node.
  As Zarr uses JSON, the `zarr.json` document MUST be parsed and interpreted as JSON. The Zarr node's `zarr.json` becomes the current metadata document.
- A `json` step reads the file at the current location as a [standalone JSON](#standalone-json) metadata document, which becomes the current metadata document.
  Its directory becomes the current location.
- An `id` step selects the declaration with the given ID in the current metadata document.
  The value of its `id` field MUST follow the [ID rules](#ids).
  Implementations MUST report an error if no declaration with the given ID exists in the current metadata document.
  The declaration is the result of the step.
  None of the step types defined by this RFC can be applied to a declaration, so with these step types an `id` step is always the last step of a locator.
  A custom step type MAY accept a declaration as the result of the previous step.

Implementations MUST report an error if a step cannot be applied to the result of the previous step, e.g. if a `json` step follows a `zarr` step or a step type defined by this RFC follows an `id` step.
Implementations MUST use the step types to determine how to access a location and MUST NOT infer it from a path string (e.g. from a `.json` suffix or a `file://` or `https://` prefix).

An extension that defines a custom step type defines its fields and which results of a previous step it accepts and produces.
Remote URLs, archives such as zip files, cloud storage and similar ways of locating data are expected to be defined as custom step types.
Implementations that do not support a step type in a locator MUST NOT attempt to resolve the locator and SHOULD treat its target as unavailable.

(rfcs:rfc8:v3:locator-step-interface-field-path)=
##### Field: `path`

The `path` field of a `relative` step is a relative path from the current location.

- Relative paths follow the relative path notation defined in [IETF RFC1808](https://datatracker.ietf.org/doc/html/rfc1808).
  Briefly, `.` and `..` are used to navigate the hierarchy and the hierarchy is separated by `/`.
- Relative paths may be used for data stored on traditional file systems as well as other storage protocols, such as HTTP or S3.
  The storage protocol is determined by how the containing document was accessed, not by the `path`.

Examples:
- `./image.ome.zarr`
- `../image.ome.zarr`
- `./registered/em.ome.zarr`
- `s0`

The `path` of a `zarr` step is a `/`-separated sequence of names of Zarr nodes below the current Zarr group, e.g. `s0` or `raw/s0`.
It MAY start with `./`, which stands for the current Zarr group and has no other effect, e.g. `./s0` is the same as `s0`.
It MUST NOT contain `..`.
To locate a Zarr node outside the current group, use a `relative` step followed by a `zarr` step without `path`.

See the [Security](#security) section for guidance on access restrictions.

(rfcs:rfc8:v3:ids)=
#### IDs

IDs identify the objects that are declared with the [`Declaration` interface](#declaration-interface).
All IDs of declarations MUST follow these rules:

- IDs MUST be non-empty strings.
- IDs MUST only use characters in the sets `a-z`, `A-Z`, `0-9`, `-`, `_` and `.`.
- IDs MAY be UUIDs, in which case they SHOULD be UUIDv7+, e.g. `01a13520-b697-70c4-979b-b52c01fbbe30`.
- IDs SHOULD NOT encode semantics, such as the name, type or location of the declared object, because such information may change while the ID needs to stay stable (see [McMurry et al. 2017](https://doi.org/10.1371/journal.pbio.2001414)).
  Human-readable information belongs in other fields, e.g. `name`.

For readability, the examples in this document use short IDs such as `"000001"`.

The `id` field of an extension in the [extension manifest](#extension-manifest) holds an extension ID, not the ID of a declaration.
Extension IDs are not subject to these rules (see [Custom type names](#custom-type-names) and [Extension IDs](#extension-ids)).

(rfcs:rfc8:v3:declaration-interface)=
#### `Declaration` interface

Every object that can be referenced by its ID is declared exactly once.
Not everything a locator can locate is a declaration: a Zarr array, for example, is located by path, not by ID. A declaration is the place where an object's `id` and its other fields are defined, e.g. an entry in a `nodes` or `coordinate_systems` array.

(rfcs:rfc8:v3:declaration-interface-schema)=
##### Schema

Every declaration MUST have the following fields:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be the type of the declared object, e.g. `"collection"` or `"multiscale"` for nodes and `"coordinate_system"` for coordinate systems. |
| `"id"` | string | yes | Value MUST be the identifier of the declared object. IDs MUST be unique within the JSON document where they are defined. IDs MUST follow the [ID rules](#ids). |

Additional fields, traits and child nodes of an object are defined on its declaration; for a node, on its [node definition](#node-definitions-and-node-references).
Everywhere else, the object is referenced with a [locator](#locator-interface).
A node that is defined elsewhere, e.g. in another metadata document, is included in a collection with a [node reference](#node-definitions-and-node-references) instead.
A node reference is itself a declaration of an entry in the collection, whose `ref` field holds a locator pointing to the referenced node.
An object is a declaration if the field that holds it requires an object that conforms to the `Declaration` interface, e.g. a node in `content` or `nodes`, or a coordinate system in `coordinate_systems`.
Locators have a `steps` field and no `id` field, so a declaration can always be distinguished from a locator.

The `type` field of the `Declaration` interface is not itself an extension point.
Whether it is open depends on the interface that builds on `Declaration`: the `type` field of a [`Node`](#node-interface) is an extension point, while the `type` field of a [`coordinate_system`](#coordinate_system-declaration-type) is not.

(rfcs:rfc8:v3:abstract-structure)=
### Abstract structure

The proposal introduces a common Node structure for different types of OME-Zarr metadata objects.
Nodes can represent images or collections, and can be nested or referenced by locator.
Collections provide a mechanism for grouping nodes and may have metadata attached to them, while nodes may carry additional metadata describing their role within a collection.
Images may be added as nodes to multiple collections.
Arbitrary user or implementation metadata may be added to collections or nodes, which is an opportunity to add metadata that is only valid for a node in the context of a collection (e.g. rendering settings).

(rfcs:rfc8:v3:abstract-structure-node)=
#### `Node` interface

This RFC defines a basic interface for an OME-Zarr metadata object, which we name `Node`.
The [Node interface](#node-interface) is a consistent JSON structure for several different types of OME-Zarr metadata object and the root only stores information used for identifying and referencing the object.

Nodes conform to the [`Declaration` interface](#declaration-interface) and therefore require the `type` and `id` fields.
Every node is either a node definition or a node reference, see [Node definitions and node references](#node-definitions-and-node-references).
The fields below are common to both forms.

(rfcs:rfc8:v3:abstract-structure-node-schema)=
##### Schema

Objects that implement `Node` have the following fields:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be a string identifying the node type. |
| `"id"` | string | yes | Value MUST be the identifier of the declared object. IDs MUST be unique within the JSON document where they are defined. IDs MUST follow the [ID rules](#ids). |
| `"name"` | string | no | Value MUST be a non-empty string intended for human-readable display. |
| `"traits"` | array | no | Value MUST be an array of `Trait` objects. [See traits section](#trait-interface). |

(rfcs:rfc8:v3:abstract-structure-node-field-type)=
##### Field: `type`

The `type` field of a `Node` defines its structure and semantics, including any additional fields it might have.
Additional functionality of a `Node` can be expressed through its [traits](#trait-interface).
This RFC defines two `Node` types: [`collection`](#collection-node-type) and [`multiscale`](#multiscale-node-type).
Each `Node` type can appear as a node definition or a node reference, see [Node definitions and node references](#node-definitions-and-node-references).
Resolution levels are not `Node`s: they are stored as [multiscale array objects](#multiscale-array-resolution-level) in the `data` field of a `multiscale` node.

The `type` field of a `Node` is an extension point.
For detail on how to extend the `type` field with new values, see [Extensions](#extensions).

(rfcs:rfc8:v3:node-references)=
#### Node definitions and node references

Every node type has two forms:

- A **node definition** stores the node itself.
  It has the fields of the [`Node` interface](#node-interface) and the body fields that its node type defines, e.g. `nodes` for a `collection` node, or `data`, `coordinate_systems` and `coordinate_transformations` for a `multiscale` node.
- A **node reference** points to a node that is defined elsewhere: the [content node](#ome-zarr-envelope) of another metadata document, or a node declared in the same or another metadata document.
  It has a `ref` field whose [locator](#locator-interface) locates that node, and none of the body fields of its node type.

Readers tell the two forms apart by their structure: the `content` of an [OME-Zarr envelope](#ome-zarr-envelope) MUST be a node definition, and an object in a `nodes` array is a node reference if it has a `ref` field and a node definition otherwise.
The `nodes` field of a [`collection` node definition](#collection-node-type) may contain both node definitions and node references, of any node type.

Node types defined by extensions follow the same rules: the extension defines the body fields of the node definition, and the node reference has the fields defined below.
A node type MUST NOT define a body field named `ref`, so that a node definition can always be told apart from a node reference.

(rfcs:rfc8:v3:node-references-schema)=
##### Schema

A node reference has the following fields:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be the node type of the referenced node. |
| `"id"` | string | yes | Value MUST be the identifier of the node reference. IDs MUST be unique within the JSON document where they are defined. IDs MUST follow the [ID rules](#ids). The value MAY differ from the `id` of the referenced node. |
| `"name"` | string | no | Value MUST be a non-empty string intended for human-readable display. |
| `"ref"` | object | yes | Value MUST be a [locator](#locator-interface) that locates the referenced node: the content node of another metadata document or a node declared in the same or another metadata document, e.g. with a final `id` step. |
| `"traits"` | array | no | Value MUST be an array of `Trait` objects. [See traits section](#trait-interface). |

A node reference MUST NOT contain any other fields.
In particular, it MUST NOT contain the body fields of its node type.

(rfcs:rfc8:v3:node-references-resolution)=
##### Resolution

Resolving a node reference means resolving its `ref` locator (see [Locator resolution](#rfcs:rfc8:v3:locator-interface-resolution)).
If the located node is a node definition, it is the referenced node.
If the located node is itself a node reference, e.g. an entry in the `nodes` field of another collection selected by an `id` step, it is resolved in turn, and the node definition at the end of this chain is the referenced node.
Every node in the chain MUST have the same `type` as the node reference, and implementations MUST report an error if it does not.

(rfcs:rfc8:v3:node-references-context)=
##### Context of a node reference

The `name` and `traits` of a node reference apply in the context of the referencing collection.
This allows a collection to add information to a node that is only valid within the collection, e.g. rendering settings or relationships to other nodes of the collection, without modifying the referenced node.

- When the referenced node is read through the node reference, i.e. from the referencing collection, its traits are the traits of the referenced node merged with the traits of the node reference.
  If both carry a trait of the same `type`, the trait of the node reference replaces the trait of the referenced node.
  Traits are replaced as a whole; their fields are not merged.
- The same rule applies to `name`: if the node reference has a `name`, it replaces the `name` of the referenced node in the context of the collection.
  Otherwise, the `name` of the referenced node applies.
- If the referenced node is reached through a chain of node references, these rules apply at each link of the chain, starting from the node definition.
  The `name` and `traits` of each node reference replace those of the node it references, so those of the node reference in the referencing collection take precedence.
- When the referenced node is read on its own, i.e. with its own metadata document as the entry point, only its own `name` and `traits` apply.
- Within the referencing document, the node is identified by the `id` of the node reference.
  Within its own document, it is identified by its own `id`.

For example, a multiscale stored in `./nuclei` carries a trait of a viewer extension:

```jsonc
// ./nuclei/zarr.json (attributes)
{
  "ome": {
    "version": "0.x",
    "extension_manifest": [...],  // lists the https://viewer-a.example.com/settings extension
    "content": {
      "type": "multiscale",
      "id": "000001",
      "name": "nuclei",
      "traits": [
        { "type": "https://viewer-a.example.com/settings#layer", "visible": true, "opacity": 1.0 }
      ],
      "data": [...],
      "coordinate_systems": [...],
      "coordinate_transformations": [...]
    }
  }
}
```

A collection references it with its own name and traits:

```jsonc
// ./zarr.json (attributes), the `nodes` field of the collection
"nodes": [
  {
    "type": "multiscale",
    "id": "000002",
    "name": "nuclei (overlay)",
    "ref": {"steps": [{"type": "zarr", "path": "./nuclei"}]},
    "traits": [
      { "type": "https://viewer-a.example.com/settings#layer", "visible": true, "opacity": 0.5 },
      { "type": "https://viewer-b.example.org/rendering#display", "colormap": "blue" }
    ]
  }
]
```

Read from the collection, the node is named `nuclei (overlay)` and has both traits of the node reference; the `Layer` trait of the node reference replaces the one of the multiscale.
Read on its own, the multiscale is named `nuclei` and has only its own `Layer` trait with an opacity of `1.0`.

(rfcs:rfc8:v3:node-references-locator-interface)=
##### Relation to the `Locator` interface

A node reference is more than a locator:

- A plain locator, e.g. in the `input` and `output` of a coordinate transformation, only identifies an object and does not declare anything.
- A node reference conforms to the [`Declaration` interface](#declaration-interface): it declares an entry of a collection with its own `id`, and it may carry a `name` and `traits` for that entry.
  Its `ref` field holds a locator pointing to the referenced node.

(rfcs:rfc8:v3:abstract-structure-traits)=
#### `Trait` interface

Each `Node` has a `traits` field that accepts a list of `Trait` objects.
The [OME-Zarr envelope](#ome-zarr-envelope) has a `traits` field as well, for traits that apply to the metadata document as a whole (see [Field: `traits`](#rfcs:rfc8:v3:ome-zarr-envelope-field-traits) of the envelope).
The node type and the traits of a node have separate roles.
The node type defines the structure of a node: which fields it has and how readers traverse it and resolve its children.
Traits define the function of a node: what the data represents and how it relates to other nodes, e.g. that a collection is a plate, a well or a scene, or that an image contains labels.
A node may carry any number of traits, so independent aspects can be combined on the same node without defining a new node type for each combination.

A `traits` array MUST NOT contain more than one trait of the same `type`.
This applies to every `traits` field, i.e. those of node definitions, node references and the [OME-Zarr envelope](#ome-zarr-envelope).
Implementations MUST report an error if a `traits` array contains several traits of the same `type`.
A trait type that needs to hold several values, e.g. one entry per acquisition of a plate, holds them in a list inside a single trait.
This keeps the trait of a given `type` on a node unambiguous, including when a [node reference](#rfcs:rfc8:v3:node-references-context) replaces it.

(rfcs:rfc8:v3:abstract-structure-traits-schema)=
##### Schema

Objects that implement `Trait` have the following fields:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be a string identifying the trait type. |

The `type` field of a trait dictates how the trait should be interpreted and defines the other fields it may contain.
Trait fields are stored inside the trait object, not on the node.
Readers that do not understand a trait MAY ignore it and still traverse the node based on its node type.

This RFC defines one trait type: [`scene`](#scene-trait-type).

The `type` field of a `Trait` is an extension point, so any extension can define its own traits following the rules set forth in the [“Extensions” section](#extensions).

(rfcs:rfc8:v3:ome-zarr-envelope)=
#### OME-Zarr envelope

The OME-Zarr envelope is the object stored under the `ome` key of a metadata document (see [Metadata storage](#metadata-storage)).
It holds the document-level fields and a single `Node` in its `content` field.

(rfcs:rfc8:v3:ome-zarr-envelope-schema)=
##### Schema

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"version"` | string | yes | Value MUST be the version of the OME-Zarr specification, as defined in previous spec versions. |
| `"extension_manifest"` | array | no | Value MUST be an array of extension objects. MUST be present if the document uses extension-defined custom types. See [Extension manifest](#extension-manifest). |
| `"traits"` | array | no | Value MUST be an array of `Trait` objects that apply to the metadata document. See [Field: `traits`](#rfcs:rfc8:v3:ome-zarr-envelope-field-traits). |
| `"content"` | object | yes | Value MUST be a `Node` object. |

The `Node` stored in the `content` field is called the content node of the metadata document.
It MUST be a node definition and has the same schema as any other node definition, e.g. one declared in the `nodes` field of a `collection` node.
Document-level fields such as `version`, `extension_manifest` and `traits` are not fields of the `Node` interface, so a node can be moved between documents (e.g. by replacing a node reference with the node definition it locates, or by splitting a node out into its own document) without adding fields to or removing fields from the node itself.
The target document still needs an `extension_manifest` that lists the extensions the node uses, and the locators in the node resolve relative to the document that contains it, so relative paths and IDs may need to be adjusted when a node is moved.

(rfcs:rfc8:v3:ome-zarr-envelope-field-traits)=
##### Field: `traits`

The `traits` field of the envelope holds [traits](#trait-interface) that apply to the metadata document as a whole rather than to its content node.

- Traits of the envelope are not traits of the content node.
  They do not travel with the content node when it is moved to another document, and they are not merged into the traits of a [node reference](#node-definitions-and-node-references) that references the content node or a node declared in the document.
- Declarations in traits of the envelope, e.g. coordinate systems, are declarations of the metadata document.
  Their IDs MUST be unique within the document, including the IDs declared in the content node, and they can be located like any other declaration, e.g. with `{"steps": [{"type": "id", "id": "…"}]}` from within the document or with `{"steps": [{"type": "zarr", "path": "./raw"}, {"type": "id", "id": "…"}]}` from another document.

For example, coordinate systems and transformations that relate a multiscale to an atlas can be stored in a trait of the envelope, next to the multiscale but outside of its node definition:

```jsonc
{
  "ome": {
    "version": "0.x",
    "traits": [
      {
        "type": "scene",
        "coordinate_systems": [
          {
            "type": "coordinate_system",
            "id": "000004",
            "name": "atlas",
            "axes": [...]
          }
        ],
        "coordinate_transformations": [
          {
            "type": "affine",
            "affine": [...],
            "input": {"steps": [{"type": "id", "id": "000002"}]},  // coordinate system "physical" of the multiscale
            "output": {"steps": [{"type": "id", "id": "000004"}]}  // coordinate system "atlas" of the scene trait of the envelope
          }
        ]
      }
    ],
    "content": {
      "type": "multiscale",
      "id": "000001",
      "name": "brain",
      "data": [...],
      "coordinate_systems": [
        {
          "type": "coordinate_system",
          "id": "000002",
          "name": "physical",
          "axes": [...]
        }
      ],
      "coordinate_transformations": [...]
    }
  }
}
```

A collection that references this multiscale does not see the `scene` trait as a trait of the multiscale, but it can locate the `atlas` coordinate system with `{"steps": [{"type": "zarr", "path": "./brain"}, {"type": "id", "id": "000004"}]}`.

(rfcs:rfc8:v3:metadata-storage)=
#### Metadata storage

Each metadata document stores one node definition as its content node, in the `content` field of its [OME-Zarr envelope](#ome-zarr-envelope).
Nodes stored in other metadata documents are included with [node references](#node-definitions-and-node-references).

##### OME-Zarr group

An OME-Zarr envelope may be stored in the `ome` key of the `attributes` container in a `zarr.json` file of a Zarr group.
This is particularly useful for defining the nodes that are stored within a Zarr group.
However, there is no limitation to only reference nodes within the Zarr group.

```jsonc
{
  // zarr.json
    "zarr_format": 3,
    "node_type": "group",
    "attributes": {
        "ome": {
            "version": "0.x",
            "content": {
                // Our `collection`-typed node fields
                // are listed here
                "type": "collection",
                "id": "000001",
                "name": "zarr.json-example",
                "nodes": [...]
            }
        }
    }
}
```

##### Standalone JSON

Metadata documents may also be stored in standalone JSON files that are stored in arbitrary locations and have a file name ending in `.json`.
Here, the OME-Zarr envelope is stored in the `ome` key of the root object.
Standalone files are useful for persisting groupings of images that may or may not be stored in the same folder hierarchy.

```jsonc
{
  // an arbitrary json
    "ome": {
        // OME-Zarr envelope keys
        "version": "0.x",
        "content": {
            // Our `collection`-typed node fields
            // are listed here
            "type": "collection",
            "id": "000001",
            "name": "standalone-example",
            "nodes": [...]
        }
    }
}
```

(rfcs:rfc8:v3:metadata-storage-consolidated)=
##### Consolidated metadata (non-normative)

This section is non-normative.

Resolving a tree of node references requires fetching the `zarr.json` of each referenced Zarr group (see [Performance](#performance)).
To reduce the number of requests, writers MAY use [Zarr consolidated metadata](https://github.com/zarr-developers/zarr-specs/pull/309) to bundle the `zarr.json` documents of referenced nodes into the `zarr.json` of the root group.
Consolidated metadata stores a copy of the `zarr.json` of every group and array below the root group as a flat mapping, keyed by the path relative to the root group.
A reader that supports consolidated metadata can then load the whole tree in a single request.
This also applies to nested collections: their `zarr.json` documents may be consolidated into the root, while they remain separate documents with their own `ome` metadata.

```jsonc
{
  // zarr.json of the root group
    "zarr_format": 3,
    "node_type": "group",
    "attributes": {
        "ome": {
            "version": "0.x",
            "content": {
                "type": "collection",
                "id": "000001",
                "name": "consolidated-example",
                "nodes": [
                    {
                        "type": "multiscale",
                        "id": "000002",
                        "name": "image",
                        "ref": {"steps": [{"type": "zarr", "path": "./image"}]}
                    }
                ]
            }
        }
    },
    "consolidated_metadata": {
        "kind": "inline",
        "must_understand": false,
        "metadata": {
            "image": {
                // copy of ./image/zarr.json
                "zarr_format": 3,
                "node_type": "group",
                "attributes": { "ome": { ... } }
            },
            "image/s0": {
                // copy of ./image/s0/zarr.json
                "zarr_format": 3,
                "node_type": "array",
                ...
            }
        }
    }
}
```

The individual `zarr.json` files remain the source of truth.
The consolidated copy is only a cache, and it can go stale when a referenced node is modified without updating the root.
Readers that support consolidated metadata use the consolidated copy when it is present, so they see outdated metadata until the root is consolidated again.
Keeping the cache consistent with the individual files would require an external transaction system, such as [Icechunk](https://icechunk.io) or a custom database.

Consolidated metadata is a pure Zarr mechanism, and this RFC adds no OME-specific rules to it.
Readers that do not support consolidated metadata fetch the `zarr.json` of each referenced node as usual.
Consolidated metadata can only cover Zarr nodes within the hierarchy of the root group; standalone JSON files and nodes outside the root group are always fetched individually.

At the time of writing, the Zarr-level specification of consolidated metadata is incomplete, which limits what this RFC can say about it.
A future revision may give more guidance once the Zarr specification is finalized.

### Node types and coordinate transformations

Building on the core building blocks and the abstract structure, the following sections define concrete node types for collections and multiscale images and their node references, and integrate coordinate systems and transformations from RFC-5.

(rfcs:rfc8:v3:collection-node)=
#### `collection` Node type

[Collections](#collection-node-type) are arbitrary groups of `Node`s which can be specialised for different use cases.
Collections can be used to group together images, including segmentations, prediction maps and other derived images as well as other data types ("nodes").
Collections can be nested.
Collections can have metadata attached, and nodes within a collection can also have node-level metadata.
Nodes within collections are either defined in the collection itself or included with [node references](#node-definitions-and-node-references), so collections do not rely on a specific file system hierarchy.

(rfcs:rfc8:v3:collection-node-schema)=
##### Schema

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be `"collection"`. |
| `"id"` | string | yes | Value MUST be the identifier of the declared object. IDs MUST be unique within the JSON document where they are defined. IDs MUST follow the [ID rules](#ids). |
| `"name"` | string | no | Value MUST be a non-empty string intended for human-readable display. |
| `"nodes"` | array | yes | Value MUST be an array of node definitions and/or node references. See below. |
| `"traits"` | array | no | Value MUST be an array of `Trait` objects. [See traits section](#trait-interface). |

This table defines a `collection` node definition, which MUST NOT have a `ref` field.
A collection defined elsewhere, e.g. in another metadata document, is included with a [`collection` node reference](#collection-node-reference).

Each item of the `nodes` field MUST be one of the following:

- a node definition of any node type, e.g. a nested `collection` node definition or a [`multiscale` node definition](#multiscale-node-type), or
- a node reference of any node type, e.g. a [`collection` node reference](#collection-node-reference) or a [`multiscale` node reference](#multiscale-node-reference).

```jsonc
{
  "ome": {
      "version": "0.x",
      "content": {
          "type": "collection",
          "id": "000001",
          "name": "experiment",
          "nodes": [
              {
                  // a node definition: it has the body field `nodes` and no `ref`
                  "type": "collection",
                  "id": "000002",
                  "name": "plate1",
                  "nodes": [...]
              },
              {
                  // a node reference: it has a `ref` and no body fields
                  "type": "multiscale",
                  "id": "000003",
                  "name": "overview",
                  "ref": {"steps": [{"type": "zarr", "path": "./overview"}]}
              }
          ]
      }
  }
}
```

(rfcs:rfc8:v3:collection-node-reference)=
#### `collection` Node reference

A `collection` node reference is an entry in the `nodes` field of a [`collection` node](#collection-node-type) that includes a `collection` node defined elsewhere, e.g. in another metadata document.
It follows the rules in [Node definitions and node references](#node-definitions-and-node-references).

(rfcs:rfc8:v3:collection-node-reference-schema)=
##### Schema

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be `"collection"`. |
| `"id"` | string | yes | Value MUST be the identifier of the node reference. IDs MUST be unique within the JSON document where they are defined. IDs MUST follow the [ID rules](#ids). The value MAY differ from the `id` of the referenced node. |
| `"name"` | string | no | Value MUST be a non-empty string intended for human-readable display. In the context of the referencing collection, it replaces the `name` of the referenced node. |
| `"ref"` | object | yes | Value MUST be a [locator](#locator-interface) that locates a `collection` node: the content node of another metadata document or a `collection` node declared in the same or another metadata document, e.g. with a final `id` step. |
| `"traits"` | array | no | Value MUST be an array of `Trait` objects. [See traits section](#trait-interface). In the context of the referencing collection, they are merged with the traits of the referenced node. |

A `collection` node reference MUST NOT contain any other fields; in particular, it MUST NOT contain the body fields of the [`collection` Node type](#collection-node-type).

For example, a collection that includes a collection stored in a standalone JSON file:

```jsonc
{
  "ome": {
      "version": "0.x",
      "content": {
          "type": "collection",
          "id": "000001",
          "name": "proj_gallery",
          "nodes": [{
              "type": "collection",
              "id": "000002",
              "name": "gallery1",
              "ref": {"steps": [{"type": "relative", "path": "../gallery.json"}, {"type": "json"}]}
          }, ...]
      }
  }
}
```

(rfcs:rfc8:v3:multiscale-node)=
#### `multiscale` Node type

A `multiscale` node represents an OME-Zarr multiscale image.
This type replaces the multiscale metadata defined in the previous versions of the OME-Zarr specification.
A `multiscale` node is a leaf node: it has no child nodes.
Its resolution levels are stored as [multiscale array objects](#multiscale-array-resolution-level) in its `data` field.
A `multiscale` node definition is either the content node of its own metadata document or nested in the `nodes` field of a `collection` node definition.
A collection includes a multiscale defined elsewhere, e.g. in another metadata document, with a [`multiscale` node reference](#multiscale-node-reference).

(rfcs:rfc8:v3:multiscale-node-schema)=
##### Schema

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be `"multiscale"`. |
| `"id"` | string | yes | Value MUST be the identifier of the declared object. IDs MUST be unique within the JSON document where they are defined. IDs MUST follow the [ID rules](#ids). |
| `"name"` | string | no | Value MUST be a non-empty string intended for human-readable display. |
| `"data"` | array | yes | Value MUST be an array of [multiscale array](#multiscale-array-resolution-level) objects. |
| `"coordinate_systems"` | array | yes | Value MUST be an array of [`coordinate_system`](#coordinate_system-declaration-type) objects. |
| `"coordinate_transformations"` | array | yes | Value MUST be an array of [`Coordinate Transformation`](#coordinate-transformation-interface) objects that relate the multiscale to its coordinate systems, as described in the requirements for multiscale transformations in the [`Coordinate Transformation` interface](#coordinate-transformation-interface). |
| `"traits"` | array | no | Value MUST be an array of `Trait` objects. [See traits section](#trait-interface).|

This table defines a `multiscale` node definition, which MUST NOT have a `ref` field.

```jsonc
{
    "ome": {
        "version": "0.x",
        "content": {
            "type": "multiscale",
            "id": "000001",
            "name": "imagepyramid1",
            "data": [
              {
                "name": "s0",
                // the `ref` of a multiscale array object locates a Zarr array;
                // it does not make the multiscale a node reference
                "ref": {"steps": [{"type": "zarr", "path": "./s0"}]}
              },
              ...
            ],
            "coordinate_systems": [...],
            "coordinate_transformations": [...],
            "traits": [...]
        }
    }
}
```

(rfcs:rfc8:v3:array-node)=
##### Multiscale Array (resolution level)

A multiscale array object represents one resolution level of an OME-Zarr multiscale image.
Multiscale array objects replace the `dataset` metadata defined in the previous versions of the OME-Zarr specification.

Multiscale array objects are not nodes: they cannot appear in a `nodes` array and cannot be the `content` of an [OME-Zarr envelope](#ome-zarr-envelope).
Instead, they are stored in the `data` field of a [`multiscale` node](#multiscale-node-type), which is a leaf node.

(rfcs:rfc8:v3:array-node-schema)=
###### Schema

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"name"` | string | no | Value MUST be a non-empty string intended for human-readable display. |
| `"ref"` | object | yes | Value MUST be a [locator](#locator-interface) that locates a Zarr array, e.g. `{"steps": [{"type": "zarr", "path": "./s0"}]}`. |
| `"downsampling_transformations"` | array | no | Value MUST be an array of [`Downsampling Transformation`](#downsampling-transformation-interface) objects, from this resolution level to the highest-resolution level. |

(rfcs:rfc8:v3:array-node-field-downsampling_transformations)=
###### Field: `downsampling_transformations`

The items of the `data` field of a `multiscale` node MUST be ordered from the highest to the lowest resolution, as in previous versions of the specification.
The first item is the highest resolution level and MUST NOT have a `downsampling_transformations` field.

Every other multiscale array object MUST have a `downsampling_transformations` field, which
- is an array of objects that conform to the [`Downsampling Transformation` interface](#downsampling-transformation-interface).
- contains and only contains either a single `scale` transformation, or a `scale` transformation followed by a `translation` transformation.

The `input` and `output` of these transformations are implicit: the `input` is the array coordinate system of the multiscale array object, and the `output` is the array coordinate system of the highest resolution level in the `data` field of the enclosing `multiscale` node (see [`Downsampling Transformation` interface](#downsampling-transformation-interface)).

```jsonc
{
  "ome": {
    "version": "0.x",
    "content": {
      "type": "multiscale",
      "id": "000001",
      "name": "our_first_pyramid",
      "coordinate_systems": [...],
      "coordinate_transformations": [...],
      "data": [
        {
          "ref": {"steps": [{"type": "zarr", "path": "s0"}]}
        },
        {
          "ref": {"steps": [{"type": "zarr", "path": "s1"}]},
          "downsampling_transformations": [
            {"type": "scale", "scale": [1, 2, 2]},
            {"type": "translation", "translation": [0, 0.5, 0.5]}
          ]
        }
      ]
    }
  }
}
```

(rfcs:rfc8:v3:multiscale-node-reference)=
#### `multiscale` Node reference

A `multiscale` node reference is an entry in the `nodes` field of a [`collection` node](#collection-node-type) that includes a `multiscale` node defined elsewhere, e.g. in another metadata document.
It follows the rules in [Node definitions and node references](#node-definitions-and-node-references).

(rfcs:rfc8:v3:multiscale-node-reference-schema)=
##### Schema

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be `"multiscale"`. |
| `"id"` | string | yes | Value MUST be the identifier of the node reference. IDs MUST be unique within the JSON document where they are defined. IDs MUST follow the [ID rules](#ids). The value MAY differ from the `id` of the referenced node. |
| `"name"` | string | no | Value MUST be a non-empty string intended for human-readable display. In the context of the referencing collection, it replaces the `name` of the referenced node. |
| `"ref"` | object | yes | Value MUST be a [locator](#locator-interface) that locates a `multiscale` node: the content node of another metadata document or a `multiscale` node declared in the same or another metadata document, e.g. with a final `id` step. |
| `"traits"` | array | no | Value MUST be an array of `Trait` objects. [See traits section](#trait-interface). In the context of the referencing collection, they are merged with the traits of the referenced node. |

A `multiscale` node reference MUST NOT contain any other fields; in particular, it MUST NOT contain the body fields of the [`multiscale` Node type](#multiscale-node-type).

For example, a collection that includes the multiscale stored in the Zarr group `./image`:

```jsonc
"nodes": [
  {
    "type": "multiscale",
    "id": "000002",
    "name": "image",
    "ref": {"steps": [{"type": "zarr", "path": "./image"}]}
  }
]
```

(rfcs:rfc8:v3:coordinate-transformations)=
#### Coordinate transformations

Coordinate systems and transformations can be stored in three locations:

- For multiscale images, they can be stored directly in the `coordinate_systems` and `coordinate_transformations` fields of the multiscale node.
- For collections of two or more images in a common coordinate system, RFC-5 defines a parent-level metadata format, which this RFC stores in the [`scene` trait](#scene-trait-type) of a collection.
  In this layout, `coordinate_transformations` define relationships between different `coordinate_systems`, which may be associated with multiscale images.
- For coordinate systems and transformations that belong to a metadata document but not to its content node, the `scene` trait can be stored in the [`traits`](#rfcs:rfc8:v3:ome-zarr-envelope-field-traits) of the OME-Zarr envelope.

For example, a transformation in a `scene` trait can relate a coordinate system of another document to one in the same document:

```jsonc
{
  "coordinate_transformations": [
    {
      "type": "translation",
      "translation": [0, 0, 100],
      // references coordinate system 'physical' defined in image_1
      "input": {"steps": [{"type": "zarr", "path": "./image_1"}, {"type": "id", "id": "000005"}]},
      // references coordinate system 'world' defined in the same document
      "output": {"steps": [{"type": "id", "id": "000002"}]}
    }
  ]
}
```

In a change from RFC-5, coordinate systems are referenced by ID and not by name.
Each `input` and `output` is a [locator](#locator-interface) that references a declaration, either in the same document or in another one.

```jsonc
{
  "ome": {
    "version": "0.x",
    "content": {
      "type": "collection",
      "name": "Tiles",
      "id": "000001",
      "traits": [
        {
          "type": "scene",
          "coordinate_systems": [
            {
              "type": "coordinate_system",
              "id": "000002",
              "name": "world",
              "axes": [...]
            }
          ],
          "coordinate_transformations": [
            {
              "type": "translation",
              "translation": [0, 0, 100],
              "input": {"steps": [{"type": "zarr", "path": "./tile_0.zarr"}, {"type": "id", "id": "000005"}]},  // references coordinate system "physical" defined in tile_0
              "output": {"steps": [{"type": "id", "id": "000002"}]}  // references coordinate system "world" defined in same node
            },
            {
              "type": "translation",
              "translation": [100, 0, 0],
              "input": {"steps": [{"type": "zarr", "path": "./tile_1.zarr"}, {"type": "id", "id": "000006"}]},  // references coordinate system "physical" defined in tile_1
              "output": {"steps": [{"type": "id", "id": "000002"}]}  // references coordinate system "world" defined in same node
            }
          ]
        }
      ],
      "nodes": [
        {
          "type": "multiscale",
          "id": "000003",
          "name": "Tile 0",
          "ref": {"steps": [{"type": "zarr", "path": "./tile_0.zarr"}]}
        },
        {
          "type": "multiscale",
          "id": "000004",
          "name": "Tile 1",
          "ref": {"steps": [{"type": "zarr", "path": "./tile_1.zarr"}]}
        }
      ]
    }
  }
}
```

(rfcs:rfc8:v3:coordinate-system)=
##### `coordinate_system` Declaration type

A coordinate system is a single type that conforms to the [`Declaration` interface](#declaration-interface).
The `coordinate_system` objects have the following fields:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be `"coordinate_system"`. |
| `"id"` | string | yes | Value MUST be the identifier of the declared object. IDs MUST be unique within the JSON document where they are defined. IDs MUST follow the [ID rules](#ids). |
| `"name"` | string | no | Value MUST be a non-empty string intended for human-readable display. |
| `"axes"` | array of Axis objects | yes | Value MUST be an array of [`Axis`](#axis-interface) objects, as defined in RFC-5. |

The `type` field of a `coordinate_system` MUST be `"coordinate_system"` and is not an extension point.

##### `Axis` interface

An `Axis` object describes one dimension of a coordinate system, as defined in RFC-5.
`Axis` objects have the following fields:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"name"` | string | yes | Value MUST be the name of the axis, as defined in RFC-5. |
| `"type"` | string | as defined in RFC-5 | Value MUST be `"index"`, `"space"`, `"time"`, `"channel"`, `"coordinate"` or `"displacement"`, or a custom type defined by an [extension](#extensions). |

Further fields, e.g. `unit`, are defined by RFC-5 and depend on the axis type.
RFC-5 defines these axis types, but calls the `index` axis type `array`; this RFC renames it to `index`.

The `type` field of an `Axis` object is an extension point.
For detail on how to extend the `type` field with new values, see [Extensions](#extensions).

##### `Coordinate Transformation` interface

The `type` field of a coordinate transformation defines its mathematical operation.
RFC-5 defines several transformation types, e.g. `identity`, `scale` and `translation` (see [Type tiers](#type-tiers) for the full list).

The `Coordinate Transformation` objects have the following fields:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be a transformation type defined in RFC-5 or a custom type defined by an [extension](#extensions). |
| `"input"` | object | yes, unless nested | Value MUST be a [locator](#locator-interface) that locates the input of the transformation. |
| `"output"` | object | yes, unless nested | Value MUST be a [locator](#locator-interface) that locates the output of the transformation. |

Additional fields MAY be added as required by the transform type.

A transformation that is nested in another transformation, e.g. in a `sequence`, `by_dimension` or `bijection` transformation, MAY omit `input` and `output`, as defined in RFC-5.

The `type` field of a `Coordinate Transformation` is an extension point.
For detail on how to extend the `type` field with new values, see [Extensions](#extensions).

Depending on the context, the `input` and `output` locators locate objects of different types:

| Context | `input` | `output` |
| - | - | - |
| **scene** | `{"steps": [{"type": "id", "id": "000002"}]}` or `{"steps": [{"type": "zarr", "path": "./imageA"}, {"type": "id", "id": "000005"}]}` | `{"steps": [{"type": "id", "id": "000003"}]}` or `{"steps": [{"type": "zarr", "path": "./imageB"}, {"type": "id", "id": "000006"}]}` |
| **Multiscale > coordinate_transformations**, from the multiscale | `{"steps": [{"type": "id", "id": "000001"}]}` (the enclosing multiscale) | `{"steps": [{"type": "id", "id": "000002"}]}` (the intrinsic coordinate system) |
| **Multiscale > coordinate_transformations**, further transformations | `{"steps": [{"type": "id", "id": "000002"}]}` (the intrinsic coordinate system) | `{"steps": [{"type": "id", "id": "000007"}]}` (another coordinate system of the multiscale) |

**Multiscale > coordinate_transformations**: In the context of multiscale transformations, the following requirements apply, as in the 0.6 specification:
- Exactly one transformation MUST have an `input` that locates the enclosing [`multiscale` node](#multiscale-node-type).
  This `input` stands for the highest resolution level, i.e. the first item in the `data` field of the multiscale.
  Lower resolution levels are related to the highest-resolution one by their [downsampling transformations](#downsampling-transformation-interface).
- The `output` of that transformation MUST locate a coordinate system in the `coordinate_systems` field of the multiscale.
  This coordinate system is the _intrinsic_ coordinate system of the multiscale.
- Further transformations MAY relate the intrinsic coordinate system to other coordinate systems in the `coordinate_systems` field of the multiscale.
  One of their `input` and `output` MUST locate the intrinsic coordinate system, and the other MUST locate another coordinate system in the `coordinate_systems` field of the multiscale.

**scene > coordinate_transformations**: In the context of transformations in a `scene` trait, e.g. between different multiscales, the following requirements apply:
- The `input` and `output` fields MUST be locators that locate the corresponding coordinate systems.

##### `Downsampling Transformation` interface

A downsampling transformation relates a lower resolution level to the highest resolution level of the same multiscale.
It is derived from the [`Coordinate Transformation` interface](#coordinate-transformation-interface), with two differences: its `input` and `output` are implicit and not written down, and only the `scale` and `translation` types are allowed.

The `Downsampling Transformation` objects have the following fields:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be either `"scale"` or `"translation"`. |
| `"scale"` | array of numbers | if `type` is `"scale"` | Value MUST be as defined for the `scale` transformation in RFC-5. |
| `"translation"` | array of numbers | if `type` is `"translation"` | Value MUST be as defined for the `translation` transformation in RFC-5. |

A downsampling transformation MUST NOT contain any other fields; in particular, it MUST NOT contain `input` or `output` fields.

The `type` field of a `Downsampling Transformation` is not an extension point.

A `downsampling_transformations` array MUST contain exactly one `"scale"` transformation, which MAY be followed by exactly one `"translation"` transformation.
The translation accounts for the offset of the origin pixel due to the downsampling grid.

The downsampling transformations of a multiscale array object are equivalent to a single coordinate transformation:

- Its input is the array coordinate system (as defined in RFC-5) of the multiscale array object that contains the transformations.
- Its output is the array coordinate system of the highest resolution level in the `data` field of the enclosing `multiscale` node.
- A single `scale` is equivalent to a `scale` transformation.
  A `scale` followed by a `translation` is equivalent to a `sequence` transformation that applies them in that order.

Array coordinate systems are implicit and have no ID, so this transformation cannot be written down as a [`Coordinate Transformation`](#coordinate-transformation-interface) with `input` and `output` locators.
It only defines how the resolution levels of a multiscale relate to each other.

(rfcs:rfc8:v3:scene-trait)=
##### `scene` Trait type

The `scene` trait MUST be an object with the following fields:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be `"scene"`. |
| `"coordinate_systems"` | array | no | Values MUST be valid instances of [`coordinate_system`](#coordinate_system-declaration-type) objects. |
| `"coordinate_transformations"` | array | yes | Values MUST be valid instances of [`Coordinate Transformation`](#coordinate-transformation-interface) objects |

A `scene` metadata object can be defined in the `traits` of a collection to enrich the collection with spatial information of the nodes within the collection.
The `scene` trait may also be used in the [`traits`](#rfcs:rfc8:v3:ome-zarr-envelope-field-traits) of the OME-Zarr envelope, to declare coordinate systems and transformations that belong to the metadata document but not to its content node.
The `scene` trait allows to clearly distinguish between the spatial information pertaining to an individual multiscale image (which is stored in the `coordinate_systems` and `coordinate_transformations` fields of the multiscale node) and the spatial information pertaining to the collection of images (which is stored in the `scene` trait of the collection).

(rfcs:rfc8:v3:extensions)=
## Extensions

This section describes an extensibility mechanism by which anyone can unilaterally extend the OME-Zarr specification and store, under the `ome` attribute of a `zarr.json` file (or any standalone JSON file), additional metadata that were not envisioned by the specification, all the while maintaining interoperability with OME-Zarr applications.

The basic principle is that an extension compliant with this extensibility mechanism can extend the specification by **defining additional, custom types**.
An OME-Zarr extension is therefore essentially a set of custom types.

### Rationale for OME-Zarr extensions

We must acknowledge from the very beginning that, by its very nature, OME-Zarr is already _de facto_ extensible, even before the word “extensibility” makes it into the OME-Zarr specification.
Anyone can craft an OME-Zarr fileset that contains data beyond what is described in the current version of the specification.
Most if not all OME-Zarr readers are inherently “permissive”, in that they will silently ignore anything that they don’t recognise or don’t expect within an OME-Zarr fileset, so that the presence of additional data will typically not result in an unreadable fileset.

However, if left unchecked, this _de facto_ extensibility could quickly become a barrier to interoperability.
If every single creator of OME-Zarr filesets can singlehandedly come up with its own way of representing a particular piece of data, then there is a risk that a particular piece of data may be understandable only by the very same implementation that created it; or (arguably even worse) that a particular piece of data may be understood _differently_ by different implementations.
Ultimately, OME-Zarr could end up as a file format that is interoperable in name only: everybody would be using OME-Zarr, but all in slightly incompatible ways.

The solution to that risk is _not_ to “close down” OME-Zarr, to mandate implementations to be non-permissive and to consider that anything that is not explicitly allowed by the specification is forbidden.
In fact, even if we wanted to do that, we would have little to no leverage to actually enforce such a policy.
Instead, we believe the proper solution is for OME-Zarr to provide a built-in extensibility mechanism.
There will be no _obligation_ for people willing to extend OME-Zarr to use the mechanism defined here (again, we would have very little leverage to enforce such an obligation anyway), but (voluntarily) using it would allow the OME-Zarr community to _manage_ the interoperability issues.

The manageability aspect is important because an extensibility system alone cannot prevent (a) the risk of a fragmented ecosystem, with an uncontrolled proliferation of redundant extensions; (b) the risk of uninterpretable extensions, that cannot be understood beyond their originating implementations.
Instead, the OME-Zarr community will need to take steps to actively monitor the extension ecosystem and intervene as needed to try avoiding redundant or concurrent extensions in favour of promoting cooperation.

In short, we propose that OME-Zarr should offer a system of _manageable_ extensibility with _minimal friction_, which would be preferred over the _de facto_ extensibility that is already offered by the very nature of OME-Zarr.

> In the rest of this document, the word “extension” will be understood as referring strictly to “an extension compliant with the extensibility mechanism proposed in this RFC”, ignoring all other possibilities of extensions.

#### Manageability

At the level of OME-Zarr implementations, “manageable extensions” means essentially two things.

(A) Extensions can be manipulated as first-class entities.

In turn, this means that:

- we can always know that extensions are being used in a given OME-Zarr fileset;
- we can know precisely which extensions are being used;
- we can know which parts of the data “belongs” to which extension;

all of that, even when using an OME-Zarr implementation that does not explicitly support any of the extensions being used.

It also means, by corollary, that extension-specific data can be “explorable”: even an implementation that does not explicitly support a given extension can still show the data coming from that extension.

(B) There can be no cross-extension conflicts.

Independently developed extensions can always co-exist within the same OME-Zarr fileset, without any risk of one extension overwriting the data from another extension or other similar issues.

#### Minimal friction

While it is clear that, in order to be manageable, OME-Zarr extensions will have to follow some rules, those rules must be as friction-less as possible.

Any friction during the development of an extension, especially if the friction is – or appears to be – somewhat arbitrary, can push developers away from the manageable extensibility system, and instead lead them to do things their own way in their own corners, using the aforementioned _de facto_ extensibility inherent to OME-Zarr (where there is no friction at all, but where the result is an “extension” that is not manageable at all by any implementation that is not explicitly aware of it).

Under the system proposed in this RFC, the rules an extension developer has to comply with are:

- the extension must have a unique ID – we deliberately don’t set any hard constraint on what the ID must look like or how it must be minted, though we do [recommend](#extension-ids) that it should be a URI of any kind;
- the extension must be declared in a dedicated [“extension manifest”](#extension-manifest) in every OME-Zarr file where it is used;
- extension-specific metadata can only be inserted at well-defined [“extension points”](#extension-points).

We believe those rules are reasonable enough and don’t create a disproportionate burden for extension developers.

### The extension system

This section describes how OME-Zarr extensions are declared and used in an OME-Zarr dataset, and lays out expectations for implementations when encountering extensions - particularly unknown ones.

Each extension used in a dataset is declared in an [extension manifest](#extension-manifest) alongside metadata about the extension itself including the extension's ID, a schema and a homepage.
Throughout the dataset, [extension-defined or custom types](#extension-defined-types) – new objects defined by the extension – are used at [extension points](#extension-points) defined by the core specification.
To ensure the unicity among different extensions of these custom types, each type's name is constructed by concatenating the extension ID with a shorter [local name](#custom-type-names).

#### Extension-defined types

In a nutshell, an OME-Zarr extension can only do one thing: provide new object types to supplement those already defined in the OME-Zarr specification.
Whenever the specification states that a `type` field within an object is an [“extension point”](#extension-points), an extension-defined type (also called a “custom type”) can be used instead of one of the pre-defined types.

An extension can then define, depending on its purpose, some custom types of [nodes](#node-interface), custom types of [coordinate transformations](#coordinate-transformation-interface), custom types of [axes](#axis-interface), etc.

A somewhat special case is the case of [trait](#trait-interface) types.
Several objects in the specification can accept an array of “trait” objects, where the type of trait is an extension point.
This is intended to allow an extension to add arbitrary metadata to any such object, simply by defining a custom type of trait.
That custom trait can be designed to hold any metadata the extension needs to represent, and can then be added to the `traits` field of another object.

It should be noted that, technically, traits are not, in fact, special at all.
A custom type of trait works exactly like a custom type of node or a custom type of coordinate transformations.
The difference lies solely in that traits are specifically intended to add arbitrary metadata to any trait-accepting object, whereas other custom types are rather intended to provide custom behaviours at well-defined points of the specification.

(rfcs:rfc8:v3:custom-type-names)=
#### Custom type names

While specification-defined types are identified by short, ad-hoc keywords (e.g. `collection`, `multiscale`, etc.), custom types are identified by a name made by concatenating:

- the extension’s own ID,
- the `#` character,
- the type’s “local name” – freely chosen by the extension’s developers, with the constraint that it MUST NOT contain a `#` character.

> The `#` character was chosen as the separator notably because it is the delimiter that marks the “fragment identifier” of a URI (as per [RFC 3986 §3.5](https://www.rfc-editor.org/info/rfc3986/#section-3.5)).
> If the extension ID is a URI (which is what [we recommend](#extension-ids)), then a custom type defined by that extension can be considered a “fragment” of that extension.

For example, if an extension with the ID `https://example.org/my-ngff-extension` defined a custom type of coordinate transformation, the type could be named `https://example.org/my-ngff-extension#non_linear_transform`, with `non_linear_transform` being the type’s local name.

This naming scheme serves two purposes.

(A) It strictly isolates the type(s) defined by one extension from all other types (either spec-defined or defined by another extension), thereby preventing conflicts across extensions (assuming the extension’s ID is unique, which it MUST be within an [extension manifest](#extension-manifest)).

Two extensions with IDs `https://example.org/my-ngff-extension` and `urn:oid:2.999.123` can both define a `foo` node type, both types can be used simultaneously in the same OME-Zarr fileset.
They are identified by `https://example.org/my-ngff-extension#foo` and `urn:oid:2.999.123#foo`, respectively, which leaves no room for ambiguity.

In the case of traits, if those same extensions both define a `bar` trait type, both traits can be used, not only in the same OME-Zarr fileset, but on the same object within the fileset.
This ensures that arbitrary metadata added by an extension are never at risk of clashing with the arbitrary metadata from another extension, even if the two extensions are developed completely independently with no explicit cooperation between their developers.

(B) It unambiguously links a custom type to the extension that defines it.

Given an extension, one can easily find all the data specific to that extension: simply get all the objects whose type name is derived from that extension’s ID.

Conversely, given a custom type, finding its defining extension only requires extracting the extension ID from the type’s name (everything before the last `#` character).

Implementations can rely on that link to allow exploring extension data, even without explicit support for the extensions that are being used.

(rfcs:rfc8:v3:extension-points)=
#### Extension points

Custom types can be used in lieu of existing types defined by the specification, at defined extension points.

An extension point is a `type` field within an object where (1) the value of the `type` field dictates how the rest of the object is to be interpreted, and (2) the OME-Zarr specification explicitly states that the allowed values in the `type` field “MAY be extended” (exact phrasing does not matter as long as the intention is clear).

At such an extension point, a custom type may be used by specifying its name (constructed [as explained above](#custom-type-names)) in the `type` field, in lieu of one of the values allowed by the specification.
The custom type, as defined by the extension it belongs to, will then dictate how the object is to be interpreted.

For example, the [locator steps](#locator-step-interface) proposed by this very RFC have an extension point: a step has a `type` field defined as accepting four values (`relative`, `zarr`, `json` and `id`); the value dictates how the entire step object is to be interpreted; and the specification explicitly states it is an extension point.
An extension could then define a new, custom type of locator step.

In the current state of the specification, the available extension points are:

* the type of a [node](#node-interface), e.g. in the `content` field of the [OME-Zarr envelope](#ome-zarr-envelope) or in the `nodes` field of a [`collection` node](#collection-node-type);
* the type of a [trait](#trait-interface), e.g. in the `traits` field of a [node](#node-interface) or of the [OME-Zarr envelope](#ome-zarr-envelope);
* the type of a [coordinate transformation](#coordinate-transformation-interface), e.g. in the `coordinate_transformations` field of a [`scene` trait](#scene-trait-type);
* the type of an [axis](#axis-interface), e.g. in the `axes` field of a [coordinate system object](#coordinate_system-declaration-type);
* the type of a [locator step](#locator-step-interface), e.g. in the `steps` field of a [locator](#locator-interface).

#### Unsupported custom types

Implementations are not expected to support every custom type they encounter.
When an implementation encounters an object whose `type` is a custom type it does not support, the following rules apply.
Some extension points add more specific rules, e.g. the [`Trait`](#trait-interface) and [`Locator Step`](#locator-step-interface) interfaces.

- The unknown type MUST NOT be treated as an error by itself.
- The implementation MUST NOT interpret the object beyond the fields that the interface of the extension point defines, except as described by the extension's schemas (see [Use of schemas](#use-of-schemas)).
- Readers that provide metadata to client code MUST make the object available to it, including the fields they do not understand.
- Implementations that rewrite a metadata document MUST preserve the object unchanged.

(rfcs:rfc8:v3:extension-manifest)=
#### Extension manifest

Any JSON file that makes use of extension-defined custom types MUST declare an extension manifest, which MUST list every extension used within the file.
The manifest is stored under the `extension_manifest` key in the [OME-Zarr envelope](#ome-zarr-envelope).

The extension manifest has several purposes, all stemming from the intention of making extensions “manageable”. Notably, it is intended to:

- allow figuring out at a glance (1) whether an OME-Zarr image is making use of extensions at all, and (2) if so, which extensions are being used;
- provide information about an extension, including pointers to human-readable documentation and machine-readable schemas.

When the metadata of an OME-Zarr image are spread over several JSON files in different Zarr groups, each file MUST carry its own manifest, listing the extensions used in that file.
Additionally, the manifest in the root-level `zarr.json` file SHOULD list every extension used in any of the downstream files, so that a reader can find out which extensions are being used in an entire image without having to check all the JSON files in the Zarr hierarchy.

The manifest MUST be an array of extension objects.
Each listed extension MUST be an object with the following fields:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"id"` | string | yes | Identifier for the extension. MUST be unique within the manifest. |
| `"version"` | string | yes | Version of the extension used in the document. |
| `"name"` | string | no | Short human-readable name, for display. |
| `"description"` | string | no | One-sentence human-readable description of the extension. |
| `"important"` | boolean | no | Whether this extension is deemed important for faithful understanding of the data. Default `false`. |
| `"homepage"` | string | no | URL to a homepage or documentation page for the extension. |
| `"schemas"` | list[Schema] | yes | Formal schemas describing the custom types defined by the extension. |

Each item in the `schemas` list MUST be an object with the following fields:

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be either `linkml` or `jsonschema`. |
| `"url"` | string | yes | A URL pointing to the schema. |

Future versions of this specification may add new types of schemas.

##### Use of schemas

An extension MUST provide at least one schema in one of the supported schema definition languages (currently `linkml` or `jsonschema`).

When using a [JSON Schema](https://json-schema.org), every custom object type defined by the extension MUST be formally described in an entry within the `$defs` key of the JSON Schema, where the name of the entry MUST match the custom type’s local name.

When using a [LinkML schema](https://linkml.io/), every custom object type defined by the extension MUST be formally described by a LinkML class definition whose name MUST match the custom type’s local name.

Readers that do not explicitly support an extension MAY use the provided schema(s) to attempt to validate the extension’s data.
If they do so, they SHOULD treat any validation error the same way as they would treat any non-compliant data.

Readers that do not explicitly support an extension MAY also use the provided schema(s) to interpret the extension’s data, as far as the schemas allow.
For example, if the schema of a custom coordinate transformation defines it as a specialization of `rotation`, a reader MAY treat it as a `rotation`.

Viewers that do not explicitly support an extension MAY use the provided schema(s) to display the extension’s data in a meaningful way, for example by using any provided human-readable labels and descriptions for the objects and fields that make up the extension’s data.

##### The `important` flag

Some extensions are intended to only add non-essential information, such as a viewer’s display settings, or a description of how the image was acquired.
A reader that ignores such extensions can still interpret the rest of the data correctly.
Other extensions may change what the data _means_, e.g. a coordinate transformation the reader cannot apply, or pixel values that are not intensities.
A reader that ignores those would be at risk of misleading its users.
The `important` flag lets writers state which case applies for any given extension.

When a reader encounters an extension that (1) it does not explicitly support and (2) is marked with `important: true`, the reader MUST emit a clear warning that the fileset being read contains an extension that is both deemed important and not understood by this reader.
The warning SHOULD include at least the ID, name, and description of the extension, as taken from the extension manifest.
In the case of an interactive application, the application MAY ask the user whether they want to proceed anyway.

Apart from this warning, the `important` flag does not affect the behaviour an implementation should adopt upon encountering an unknown type, which is described in [Unsupported custom types](#unsupported-custom-types).

### Examples

#### A custom locator step

This example illustrates an extension with ID `https://ngff.example.org/omero` that adds a custom type of locator step that points to an image on an OMERO server rather than to a file.
The step does not depend on a previous step, so it is the first step of the locator.
It resolves to the metadata document of the OMERO image.

```jsonc
{
    "ome": {
        "version": "0.x",
        "extension_manifest": [
            {
                "id": "https://ngff.example.org/omero",
                "version": "0.3",
                "name": "OMERO connector extension for OME-Zarr",
                "description": "An extension to allow referring to remote OMERO images from within an OME-Zarr image.",
                "homepage": "https://ngff.example.org/omero/",
                "schemas": [
                    {
                        "type": "jsonschema",
                        "url": "https://schemas.ngff.example.org/omero/0.3/omero.json"
                    }
                ]
            }
        ],
        "content": {
            "type": "collection",
            "id": "000003",
            "nodes": [
                {
                    "name": "original-acquisition",
                    "type": "multiscale",
                    "id": "000001",
                    "ref": {
                        "steps": [
                            {
                                "type": "https://ngff.example.org/omero#omero_image",
                                "url": "https://omero.example.org/webclient/?show=image-48213",
                                "host": "omero.example.org",
                                "port": 4064,
                                "image_id": 48213
                            }
                        ]
                    }
                },
                {
                    "name": "segmentation",
                    "type": "multiscale",
                    "id": "000002",
                    "ref": {"steps": [{"type": "zarr", "path": "./segmentation"}]}
                }
            ]
        }
    }
}
```

The JSON-Schema for that extension could be:

```jsonc
{
    "$defs": {
        "omero_image": {
            "description": "A locator step that points to an image on an OMERO server.",
            "properties": {
                "type": {
                    "description": "The object's type",
                    "type": "string"
                },
                "url": {
                    "description": "Full URL to the image.",
                    "type": "string"
                },
                "host": {
                    "description": "The hostname of the OMERO server.",
                    "type": "string"
                },
                "port": {
                    "description": "The TCP port to use when connecting to the server.",
                    "type": "integer",
                    "default": 4064
                },
                "image_id": {
                    "description": "The ID of the image on the OMERO server.",
                    "type": "integer"
                }
            },
            "required": [
                "type",
                "url",
                "host",
                "image_id"
            ],
            "type": "object"
        }
    }
}
```

A LinkML schema for the same extension, if one were provided, could be:

```yaml
id: https://ngff.example.org/omero-extension-linkml-schema
name: OMERO connector extension for OME-Zarr
prefixes:
    linkml: https://w3id.org/linkml/
    omero: https://ngff.example.org/omero#
default_prefix: omero
imports:
    - linkml:types
default_range: string
classes:
    omero_image:
        description: A locator step that points to an image on an OMERO server.
        attributes:
            type:
                description: The object’s type.
                required: true
            url:
                description: Full URL to the image.
                range: uri
                required: true
            host:
                description: The hostname of the OMERO server.
                required: true
            port:
                description: The TCP port to use when connecting to the server.
                range: integer
                ifabsent: int(4064)
            image_id:
                description: The ID of the image on the OMERO server.
                range: integer
                required: true
```

#### A custom coordinate transformation type

In this example, a `https://ngff.example.com/transforms` extension defines a custom type of coordinate transformation that uses the “thin plate spline” technique.

```jsonc
{
    "ome": {
        "version": "0.x",
        "extension_manifest": [
            {
                "id": "https://ngff.example.com/transforms",
                "version": "0.1",
                "name": "OME-Zarr additional transforms",
                "description": "An extension providing additional coordinate transformations.",
                "homepage": "https://example.com/ngff-extensions/transforms/",
                "schemas": [
                    {
                        "type": "jsonschema",
                        "url": "https://schemas.example.org/transforms/0.1/transforms.json"
                    }
                ]
            }
        ],
        "content": {
            "type": "collection",
            "id": "000001",
            "nodes": [ /* ... */ ],
            "traits": [
                {
                    "type": "scene",
                    "coordinate_systems": [
                        {
                            "type": "coordinate_system",
                            "id": "000002",
                            "name": "physical",
                            "axes": [
                                {"name": "y", "type": "space", "unit": "micrometer"},
                                {"name": "x", "type": "space", "unit": "micrometer"}
                            ]
                        },
                        {
                            "type": "coordinate_system",
                            "id": "000003",
                            "name": "registered",
                            "axes": [
                                {"name": "y", "type": "space", "unit": "micrometer"},
                                {"name": "x", "type": "space", "unit": "micrometer"}
                            ]
                        }
                    ],
                    "coordinate_transformations": [
                        {
                            "type": "https://ngff.example.com/transforms#thin_plate_spline",
                            "input": {"steps": [{"type": "id", "id": "000002"}]},
                            "output": {"steps": [{"type": "id", "id": "000003"}]},
                            "control_points": {
                                "ref": {"steps": [{"type": "zarr", "path": "./tps/control_points"}]}
                            },
                            "regularization": 0.01
                        }
                    ]
                }
            ]
        }
    }
}
```

#### Viewer rendering states

In this example, two OME-Zarr viewers, “Viewer A” and “Viewer B” each have their own extension providing a custom trait to store their own display settings for the same image.

```jsonc
{
    "ome": {
        "version": "0.x",
        "extension_manifest": [
            {
                "id": "https://viewer-a.example.com/settings",
                "version": "0.1",
                "name": "Viewer-A visualisation settings",
                "description": "An extension to store Viewer A-specific settings into an OME-Zarr image",
                "homepage": "https://viewer-a.example.com/",
                "schemas": [
                    {
                        "type": "jsonschema",
                        "url": "https://viewer-a.example.com/ngff/schemas/settings-0.1.json"
                    }
                ]
            },
            {
                "id": "https://viewer-b.example.org/rendering",
                "version": "0.2",
                "name": "Viewer-B visualisation settings",
                "description": "An extension to store Viewer B-specific settings into an OME-Zarr image",
                "homepage": "https://viewer-b.example.org/",
                "schemas": [
                    {
                        "type": "jsonschema",
                        "url": "https://viewer-b.example.org/ngff-embedded-settings.json"
                    }
                ]
            }
        ],
        "content": {
            "type": "collection",
            "id": "000001",
            "nodes": [
                {
                    "name": "nuclei",
                    "type": "multiscale",
                    "id": "000002",
                    "ref": {"steps": [{"type": "zarr", "path": "./nuclei"}]},
                    "traits": [
                        {
                            "type": "https://viewer-a.example.com/settings#layer",
                            "visible": true,
                            "opacity": 1.0,
                            "shader": "void main() { emitRGB(vec3(0.0, 0.0, toNormalized(getDataValue()))); }"
                        },
                        {
                            "type": "https://viewer-b.example.org/rendering#display",
                            "colormap": "blue",
                            "contrast_limits": [110, 3800],
                            "gamma": 1.0,
                            "blending": "additive"
                        }
                    ]
                }
            ]
        }
    }
}
```

### Recommendations for extension designers

As its name implies, this section is primarily intended for people willing to create OME-Zarr extensions.
What follows are _recommendations_ only, because none of it is really enforceable by an OME-Zarr implementation – any attempt to enforce those recommendations would be a source of friction, which we are [keen to avoid](#minimal-friction).

#### Extension IDs

Extension IDs are a critical component of the proposed extensibility system.

In effect, they need to be _globally unique_: two extensions must not have the same ID. If two extensions happened to have the same ID, then:

- the two extensions could never be used in the same OME-Zarr document;
- even when only one extension is used in a given OME-Zarr document, implementations would have no way of knowing _which_ of the two identically identified extensions is the one being used.

> Formally, this RFC only requires that extension IDs be unique _within an [extension manifest](#extension-manifest)_, because that is the only thing an OME-Zarr implementation can actually enforce.
> How to ensure that extension IDs are _globally_ unique is out of reach for OME-Zarr implementations.
> Global uniqueness of extension IDs is a concern for the OME-Zarr community as a whole (and extension developers in particular), not a concern for OME-Zarr implementations.

How, then, can we ensure that extension IDs are in effect globally unique?

Global uniqueness of identifiers is not, of course, a new problem specific to OME-Zarr.
Well-known solutions to this problem include:

- having a central registry of extensions which takes care of allocating unique IDs;
- mandating that IDs must be random IDs picked up in a space that is large enough that for all purposes the risk of colliding IDs is virtually nil (e.g. [UUIDs](https://www.rfc-editor.org/info/rfc9562/)).

We reject the use of a central registry for the purpose of allocating extension IDs.
Either the use of such a registry would be mandatory (“implementations MUST reject an unregistered extension”), which would cause too much friction, or the registry would be informative only (implementations do not have to check whether an extension is registered), in which case the registry would not really do anything to ensure uniqueness of extension IDs.

We also believe that mandating the use of UUIDs would be too prescriptive.

Instead, we favour a system where the decision is, in effect, left to individual extension developers, but with a recommendation that extension IDs should be [**URIs**](https://www.rfc-editor.org/info/rfc3986/).

URIs as extension IDs will give extension developers the flexibility of deciding for themselves which uniqueness scheme they want to use.
Unicity will be ensured, as long as the rules for whichever scheme they choose are respected.

Randomness-based, registration-less identifiers will be possible through the `urn:uuid:` scheme (e.g., `urn:uuid:1D2845F8-DF2F-41B2-9744-83E4348D5D99`).
Non-random IDs will be possible through various schemes, offering a choice of the authority used to guarantee uniqueness, for example:

- `https:` scheme for DNS-based unique names (e.g. `https://example.org/my-ngff/extension`);
- `doi:` scheme for [Digital Object Identifiers](https://www.doi.org/) (e.g. `doi:10.NNNN/XXX`);
- `urn:oid:` scheme for [Object Identifiers](https://oid-base.com/) (e.g. `urn:oid:2.999.123`);
- etc.

Conceptually, this solution is akin to using the [IANA registry of URI schemes](https://www.iana.org/assignments/uri-schemes) as the root node of a distributed registry.

This recommendation to use URIs provides the following guarantees:

- Collisions between extension IDs are completely avoided for all _well-behaved actors_ (extension developers who follow the recommendation of using URIs for their extension ID and who follow the rules of the URI scheme they chose).
- Collisions are only possible between _careless actors_ (extension developers who either don’t use a URI scheme at all, or use a URI scheme without following its uniqueness rules).
- Importantly, a careless actor cannot cause a conflict with a well-behaved actor, unless they _deliberately_ choose to use someone else’s namespace – in which case they are not merely a careless actor, they are an _ill-intentioned actor_.

We believe this is an acceptable compromise between (a) the need for global uniqueness of extension IDs and (b) the need for a simple, friction-less system.

> The absence of guaranteed protection against “ill-intentioned actors” is regrettable, but it’s unclear whether any other ID scheme could in fact provide protection against such actors.
> Even a mandatory central registry that would have sole authority to allocate IDs would not do, because there would be nothing preventing an ill-intentioned actor from deliberately reusing the registry-allocated ID of a pre-existing extension.

An additional benefit of using URIs for extension IDs is that it opens the possibility, should that be desired, to distinguish extensions by their URI namespace.

For example, we could have a dedicated namespace in the `https:` scheme for “community-initiated” extensions, to distinguish extensions that are created after initial agreement of (a part of) the OME-Zarr community (several members of the community agreeing that OME-Zarr is lacking something and proposing an extension to fill the gap) from the general case of extensions created by anyone.
Whether such a distinction would be useful is open to discussion, but should it be desired, it could easily be done, without requiring any technical change to the specification (e.g., no updates to the definition of the [extension manifest](#extension-manifest)), by reserving a namespace (maybe something like `https://omezarr.openmicroscopy.org/community/`) for such extensions, and deciding that minting an ID under that namespace requires some agreement from the community.
This would seem to contradict the requirement that no agreement is ever needed to create an extension, but this would in fact be acceptable because agreement would only be needed to create an extension _in the “community-initiated extensions” namespace_ – anyone would still be free to create extensions with IDs outside of that namespace.

Lastly, and though this is not an explicit requirement of the proposed extensibility system (or of OME-Zarr in general), URIs for extension IDs would also facilitate making OME-Zarr data (including any extension-defined data) available in [RDF](https://www.w3.org/TR/rdf11-primer/) (for connection with the semantic web), since any URI is, by definition, a legal identifier for a RDF resource.

#### Versioning of extensions

OME-Zarr as a whole is intended to be

- backward-compatible: an OME-Zarr reader compliant with OME-Zarr _1.x_ can read data compliant with any prior minor version _1.x-n_;
- forward-compatible: an OME-Zarr reader compliant with OME-Zarr _1.x_ can read data compliant with any later minor version _1.x+n_ (ignoring anything that was added to the specification after version _1.x_).

(See [RFC-13](https://ngff.openmicroscopy.org/rfc/13/index.html) for details.)

It is therefore strongly recommended that extension developers adopt a similar principle with their extensions.

That is, once an extension has been made available, it may only be changed in such a way that interoperability with any previous version is preserved.
If breaking changes are needed at some point, then a _new_ extension should be designed instead, with a distinct extension ID.

> If the extension ID is a URI ([as recommended](#extension-ids)), and if the selected URI scheme allows it, then it may be a good idea to embed the “major” version number of the extension directly in the URI (e.g. `https://example.org/my-ngff-extension/v2`), thereby ensuring that bumping the major version number results in a new, distinct extension ID.

The `version` field within the [extension manifest](#extension-manifest) can then be used to distinguish between minor, compatible versions.

Failing to follow this recommendation (by introducing breaking changes in different versions of an extension with the same ID) would make an extension more difficult to explicitly support by implementation developers (since they will have to keep track of the breaking changes between versions), and may ultimately result in developers deciding that supporting such an extension is not worth the effort.

Whether this recommendation is followed or not, the versioning policy of an extension should be clearly stated in the extension’s documentation, so that would-be implementers know what to expect.

#### Extensibility of extensions

Extensions can themselves be extensible.

Any extension is free to define its own [extension points](#extension-points) as needed, that could be used by _another_, independent extension that provides its own custom types for the original extension’s extension points.

This includes the use of [traits](#trait-interface): whenever an extension defines an object, it is free to decide whether that object should accept a `traits` field intended to store arbitrary traits (including traits defined by any other extension).

It is the responsibility of the extension’s designers to clearly document what are the extension’s extension points (if any), so that developers wishing to implement support for that extension know whether to expect custom types – the same way that it is the responsibility of the OME-Zarr specification to clearly define what are the extension points in the specification itself.

#### Scope of an extension

An OME-Zarr extension can have a “narrow” focus, and define only a handful of custom types – maybe even only one custom type.

Conversely, an extension can also have an overly broad scope, and define a large set of custom types intended to do “everything that the extension’s designer has always wanted to do with OME-Zarr, and that could not be done with the specification alone”.

Technically, there are no differences between a “narrow-focused” extension that does only one thing and a “large-scoped” extension that scratches all its designer’s itches at once.
We expect both kinds of extensions (and everything in between) to be developed within the OME-Zarr community.

However, we tentatively suggest that several narrow-focused extensions are, in general, preferable over a single, large-scoped one.

#### Naming

[RFC-15](../../../15/index.md) recommends that extensions follow the same `snake_case` style as the specification for their keys and for the local names of their custom types, e.g. `non_linear_transform` rather than `NonLinearTransform`.
The examples in this RFC follow that recommendation.

#### Reasonable usage of the `important` flag

The [`important` flag](#the-important-flag) is intended to allow the designer of an extension to mark it as being “important” for correctly understanding the data containing in an OME-Zarr fileset.

Extension designers should be mindful of using that flag sparingly, even if they are convinced that their extension is the most important of all.
If all extensions were to be marked as “important”, then this would defeat the purpose of that flag.

We suggest that extension developers ask themselves a question along the lines of “is there a risk of catastrophically misinterpreting the data if the OME-Zarr application does not specifically know about this extension?” before setting the `important` flag.

(rfcs:rfc8:v3:type-tiers)=
## Type tiers

All object types that may be found in an OME-Zarr JSON file ultimately belong to one of two categories: **built-in types**, which are defined by the OME-Zarr specification, and **custom types**, which are [defined by extensions](#extension-defined-types).

Built-in types are identified by a specification-defined keyword, while custom types are identified by a name derived from the identifier of the extension that defines them, as explained in the [“Custom type names” section](#custom-type-names).

Built-in types can further be subdivided into **core types**, **recommended types**, and **optional types**.
As the name suggests, the difference between the three categories lies in what is required from OME-Zarr implementations: a compliant OME-Zarr implementation MUST support all core types, SHOULD support recommended types, and MAY support optional types.

Custom types are initially all OPTIONAL. However, future revisions of the specification may promote an extension, if there is agreement within the community (through the specification revision process, that is RFCs) that the extension is well designed, useful, and widespread enough to warrant such a promotion.
The custom types of a promoted extension then become recommended types or, exceptionally, core types (see [Promoting an extension to the specification](#promoting-an-extension-to-the-specification)).

The following table recapitulates the currently defined built-in types along with their assigned tier.

| Type name | Type of… | Tier | Origin |
| - | - | - | - |
| `collection` | Node (node definition or node reference) | Core type | This RFC |
| `multiscale` | Node (node definition or node reference) | Core type | This RFC |
| `relative` | Locator Step | Core type | This RFC |
| `zarr` | Locator Step | Core type | This RFC |
| `json` | Locator Step | Core type | This RFC |
| `id` | Locator Step | Core type | This RFC |
| `scene` | Trait | Core type | This RFC |
| `coordinate_system` | Declaration | Core type | This RFC |
| `index` | Axis | Core type | RFC-5 (as `array`, renamed by this RFC) |
| `space` | Axis | Core type | RFC-5 |
| `time` | Axis | Core type | RFC-5 |
| `channel` | Axis | Core type | RFC-5 |
| `coordinate` | Axis | Core type | RFC-5 |
| `displacement` | Axis | Core type | RFC-5 |
| `anatomical` | Axis orientation | Recommended type | RFC-4 |
| `identity` | Coordinate Transformation | Core type | RFC-5 |
| `scale` | Coordinate Transformation | Core type | RFC-5 |
| `translation` | Coordinate Transformation | Core type | RFC-5 |
| `sequence` | Coordinate Transformation | Core type | RFC-5 |
| `map_axis` | Coordinate Transformation | Recommended type | RFC-5 |
| `affine` | Coordinate Transformation | Recommended type | RFC-5 |
| `rotation` | Coordinate Transformation | Recommended type | RFC-5 |
| `by_dimension` | Coordinate Transformation | Recommended type | RFC-5 |
| `displacements` | Coordinate Transformation | Optional type | RFC-5 |
| `coordinates` | Coordinate Transformation | Optional type | RFC-5 |
| `bijection` | Coordinate Transformation | Optional type | RFC-5 |

Any future RFC that defines its own types MUST explicitly state for each type whether it is intended that implementations MUST support it (categorizing it as a core type), SHOULD support it (categorizing it as a recommended type), or MAY support it (categorizing it as an optional type).
A type defined without such an explicit statement is inferred to be an optional type.

## User stories

### 1. Visualize multiple images at once
Several viewers are capable of visualizing multiple images, that can map to a common coordinate space, at once.
Examples are Webknossos, Neuroglancer, MoBIE and OMERO.figure.
All of these tools have developed their own JSON-based metadata to combine multiple images in a collection, see "[Prior art and references](#prior-art-and-references)".
In addition to mere path references of the images, this metadata also contains information about coordinate transforms and rendering settings.

As there is no standard-compliant way in OME-Zarr to describe multiple images in one entity, users need to copy multiple links to interoperably visualize multiple images.

RFC-5 introduced the `scene` metadata, which partially solved this issue.
However, with this proposal we aim to embed it in a more flexible collection mechanism.

### 2. m:n segmentations
While OME-Zarr has support for attaching labels to images, the support is not sufficient for many use cases.
There are multiple label images that can be attached to a single image.
This is a 1:n relationship.
However, m:n relationships would be desired because labels might be related to multiple images.
Examples for that are:
- Multiple correlated images express the same feature that is being labeled.
- Channels are stored in multiple images instead of in the same image.

Additionally, there are other types of derived images, such as prediction maps, which cannot currently be represented by OME-Zarr.
In comparison to label maps, where each voxel is assigned a discrete ID, prediction maps have a channel per segmentation class (or similar) and each voxel is assigned a probability or other continuous value.

### 3. Shallow copies of images with segmentations
Many workflow engines operate by taking input images and producing output images.
In many cases, it is desired to keep the input images unchanged.
Let's assume the example of a pixel classification task.
This task would take an OME-Zarr image as input and produce a prediction map.
To express the relationship between input image and output prediction, the task could create a collection that contains the prediction and links to the image (i.e. shallow copy).
The output collection could then be used to visualize both at the same time.
This is applicable to a wide variety of workflow tasks with the result that the outputs of each task can be visualized or further processed independent of other tasks.

```
├─ input_image.zarr
│  ├─ zarr.json # OME-Zarr multiscale
│  ├─ 0
│  └─ ...
└─ output_collection.zarr
   │  # includes collection metadata and link to "../input_image.zarr"
   ├─ zarr.json
   └─ prediction.zarr
      ├─ zarr.json # OME-Zarr multiscale
      ├─ 0
      └─ ...
```

Examples for such workflow systems:
- [Voxelytics](https://voxelytics.com)
- [Fractal](https://fractal-analytics-platform.github.io/)
- [Nextflow](https://www.nextflow.io/)

### 4. Correlative imaging

Several applications in microscopy and other imaging domains involve the acquisition of images of the same object from different angles or with different imaging modalities.
Examples of such applications are (among others) the following:
- Correlative light and electron microscopy (CLEM): In this case, a sample is examined with both electron and light microscopy, both of which feature their own sets of spatial dimensions.
  A set of coordinate transformations is used to map between the different images.
- Multiview lightsheet: For this application, lightsheet microscopes acquire multiple views of the same object from different angles.
  A set of coordinate transformations is used to map between the different views.
- Multimodal medical imaging: Different imaging modalities (e.g., CT, MRI, PET, etc), are often used either in conjunction or at different timepoints to observe the same object or anatomical structure.

Such applications require the storage of collections of images and their mutual relationships, the metadata for which has already been defined by RFC-5 (Coordinate Transformations in OME-NGFF).
In the context of RFC-5, images are part of a collection if they share a common coordinate space that is defined by coordinate systems and coordinate transformations.
Since the relationships between images are already defined in a graph-like schema as proposed in this RFC, the transformations metadata can be represented as a specialized collection with coordinate systems and transformations as traits of the collection and its nodes.
In a way, coordinate transformations and systems simply become a subset of the more general collection concept.


### 5. High Content Screening (HCS) plates

OME-Zarr high content screening plates are a current example of a narrowly defined type of collection.
They allow grouping OME-Zarr images in multiple hierarchy levels: A plate contains wells, which are organized as row folders with column subfolders in each.
Each well folder can contain a number of images.
There is defined metadata about which wells are in a plate and about which images are in a well at the different hierarchy levels, typically with some additional optional metadata like the acquisitions that exist in a plate and which image belongs to which acquisition.

This hierarchy is very useful for typical experiments where researchers imaged a multi-well plate.
Multiple viewers like MoBIE, napari & ViZarr support displaying the different wells arranged in the plate format given the OME-Zarr HCS metadata, thus avoiding the need for tool-specific metadata and showing the benefits of such collection concepts.

The current HCS spec also has its limitations: It has a strict definition of potential metadata fields at the plate and well level.
There are multiple areas where it would be interesting to extend this spec.
There are [ongoing discussions](https://github.com/ome/ngff/pull/137) about whether individual microscope fields of view (ie. well) should be stored as individual OME-Zarr images or as a single OME-Zarr image and how one would represent [different processing intermediates in a plate](https://forum.image.sc/t/how-to-build-hcs-zarrs-with-multiple-image-types-per-fov/119329).
In these contexts, the current HCS spec lacks flexibility to get additional metadata about how images in a well are related and what a viewer should do with them.
For example, depending on whether an OME-Zarr image in a well is an individual field of view of a given acquisition, a second acquisition of the same region in a plate or an image derived from a given processing operation, the optimal viewer default on whether to show or not show multiple images at once will vary.
A flexible mechanism for attaching metadata to nodes, such as `traits`, would allow us to better define such image metadata.
A more flexible HCS collection system could also allow to provide advanced metadata on well positions [when wells have different sizes](https://github.com/ome/ome-zarr-py/issues/240) or address other edge-cases in the current HCS configuration.


### 6. Image Archive
Data archives that support deposition and access to OME-Zarr formatted images have two primary use cases for collections of images.
For the first, users submitting data to deposition databases need ways to aggregate collections of images in their data upload structure, and do so in a way that supports describing how those images relate (e.g. parts of the same acquisition series, plate/well data as mentioned above).
This can then be parsed during data submission, and used to create appropriate database records.

Secondly, when providing outgoing access to data, archives want to provide groupings of images that allow compatibility with data exploration and visualisation tools.
Given the increasingly rich ecosystem of these tools (mentioned across these use cases, and including grid views, segmentations, multiple images and plate/well data) standardisation is necessary to avoid the need to produce view/exploration schema for each tool.

### 7. Rendering settings
Viewers, such as Webknossos, Neuroglancer, MoBIE and OMERO.figure, are capable of visualizing multiple OME-Zarr images ("layers") in a view.
To share such a view, metadata serialization is required that contains not only links to the images, but also attached metadata of the rendering state.
The rendering state of a collection might contain locations, rotation angles, coordinate systems as well as rendering state of individual layers.
The rendering state of layers might contain pixel transformations (e.g. min/max scaling, colors, shaders), coordinate transformation overrides, visibility settings.

Some of these rendering state attributes might be compatible across implementations, but others might not.
This proposal does not intend to provide a specification for the rendering state itself, but provide metadata containers to store such viewer-specific state.


### 8. Grouping together remote images

When building upon images that have been published by others, it might be useful to create virtual groupings of multiple remotely stored images.
For example, a lab might create automatic segmentations of a large image that has been published by another lab.
While the segmentation would now be published on its own, it could still be published with a link to the original images so that viewers are able to show the segmentation as an overlay on the original data.

### 9. Adding other datatypes to images
When processing images in the OME-Zarr format, a diversity of derived data like segmentation, probability maps, meshes, tables and other formats can be generated.
This proposal does not intend to provide a specification to all these datatypes, but to define the metadata of how related data in Zarr or other formats can be linked to OME-Zarr images.

For  past proposals that have proposed adding datatypes such as [tables](https://github.com/ome/ngff/pull/64) have focused on how tables can be serialised to OME-Zarr.
As these proposals did not proceed to become part of the OME-Zarr spec, different implementers have built their own sub-specs for tables (see e.g. the [ngio table definition](https://fractal-analytics-platform.github.io/ngio/v0.3.2/table_specs/overview/) coming from the Fractal project or the [label table](https://mobie.github.io/specs/mobie_spec.html#table-data) in MoBIE).
While future proposals and extensions may define datatypes like tables more strictly, this proposal offers a general way to make such additional data types discoverable.

### 10. Gallery / grid views

It is useful to visualise similar images in a grid view where all images are visible as "thumbnails", which in the case of OME-Zarr can simply be the lowest resolution version of the data.
Like this, users can have an overview of all the data and can then decide to "zoom in" on some datasets to explore them in higher resolution.

Implementations of this concept include:
- [Zarrcade](https://github.com/JaneliaSciComp/zarrcade)
- [BioFile Finder](https://bff.allencell.org/)
- [MoBIE grid views](https://mobie.github.io/tutorials/image_grids_and_tables.html)
- [OME2024 NGFF challenge](https://ome.github.io/ome2024-ngff-challenge/)

For example, [this table](https://docs.google.com/spreadsheets/d/1t5xB0p0zd2-a6ynV-JAuLJqs-mg-pFFikhfmQGZwRpI/edit?usp=sharing) defines a MoBIE grid view of three OpenOrganelle vEM images along with label images of mitochondria segmentation.
It can be opened in MoBIE via the "Open Simple Collection Table" menu entry:

![MoBIE grid view](../../assets/mobie_grid_view.jpg)

Note: this use case can be served by local Collections but will most benefit from remote references, which has been deferred to a subsequent RFC.

### 11. Training crops cut from non-OME-Zarr sources

Machine-learning pipelines train on small patches ("crops") cut from published datasets.
The sources may be OME-Zarr images, but are often archived in other formats such as TIFF, MRC, HDF5 and N5.
A data preparation pipeline downloads the files, cuts the planned crops at several resolution levels, writes them as OME-Zarr images, and finally tensorizes them for training.
For reproducibility, four questions should be answerable from the metadata: how the image was made (software, environment, parameters, time); which file the voxels came from, and whether that file has changed since; where in the source volume each crop sits, at each level; and which parts of the image hold data and what was deliberately omitted.

The first question is answered by a provenance record on the node, such as the [`provenance:` Zarr convention](https://github.com/BioImageTools/zarr-convention-provenance), which lists the steps that made it with their inputs and outputs as paths, URIs or identifiers.
The other three are relationships, and a provenance record cannot express them: its references are strings, not references to declared objects with coordinate systems, so nothing ties "the file this image was cut from" to a frame or an extent, and nothing says that the raw image and its label share a frame other than a repeated coordinate-system name.

With this proposal the volume is written as a collection rather than as one image with nested labels.
The raw image and its label are sibling multiscales placed in a shared coordinate system by the `scene` trait.
The remaining relationships need additions that this RFC leaves to [future work](#future-possibilities): each image would name the file it was cut from with a reference to a node that stands for that file, whose own array index space is a coordinate system of that node, so the crop offset becomes a transform between two declared frames rather than a convention; the planned crops would be nodes with an extent and a reference to the image, not copies of its bytes; and the provenance record, which stays beside `ome` in the node's attributes, would name the same nodes by their `id`, so a reader can join how a node was made with what it is to the other nodes.

## Other Examples

The examples below demonstrate combinations of various features in this proposal.
Further examples can be found under https://github.com/normanrz/ngff-rfc8-collection-examples/.

### A multiscale group with a single resolution level

```jsonc
{
  "ome": {
    "version": "0.x",
    "content": {
      "type": "multiscale",
      "name": "multiscales_example",
      "id": "000001",
      "data": [
        {
          "ref": {"steps": [{"type": "zarr", "path": "./s0"}]}
        }
      ],
      "coordinate_systems": [
        {
          "type": "coordinate_system",
          "id": "000002",
          "name": "physical",
          "axes": [...]
        }
      ],
      "coordinate_transformations": [
        {
          "type": "scale",
          "scale": [0.9, 0.45, 0.45],
          "input": {"steps": [{"type": "id", "id": "000001"}]},
          "output": {"steps": [{"type": "id", "id": "000002"}]}
        }
      ]
    }
  }
}
```

### A multiscale group with two resolution levels

```jsonc
{
  "ome": {
    "version": "0.x",
    "content": {
      "type": "multiscale",
      "name": "multiscales_example",
      "id": "000001",
      "data": [
        {
          "ref": {"steps": [{"type": "zarr", "path": "./s0"}]}
        },
        {
          "ref": {"steps": [{"type": "zarr", "path": "./s1"}]},
          "downsampling_transformations": [
            {"type": "scale", "scale": [1, 2, 2]},
            {"type": "translation", "translation": [0, 0.5, 0.5]}
          ]
        }
      ],
      "coordinate_systems": [
        {
          "type": "coordinate_system",
          "id": "000002",
          "name": "physical",
          "axes": [...]
        }
      ],
      "coordinate_transformations": [
        {
          "type": "scale",
          "scale": [0.9, 0.45, 0.45],
          "input": {"steps": [{"type": "id", "id": "000001"}]},
          "output": {"steps": [{"type": "id", "id": "000002"}]}
        }
      ]
    }
  }
}
```

### A collection with a multiscale and a nested collection

```jsonc
{
    "ome": {
        "version": "0.x",
        "extension_manifest": [
            {
                "id": "https://example-viewer.org/ngff",
                "version": "1.0",
                "schemas": [{"type": "jsonschema", "url": "https://example-viewer.org/ngff/schema.json"}]
            }
        ],
        "content": {
            "type": "collection",
            "id": "000001",
            "name": "jrc_hela-1",
            "nodes": [
              {
                "name": "raw",
                "type": "multiscale",
                "id": "000002",
                "ref": {"steps": [{"type": "zarr", "path": "./raw"}]},
                "traits": [
                    {
                        "type": "https://example-viewer.org/ngff#settings",
                        "is_disabled": true
                    }
                    // ... further traits, e.g. from other extensions
                ]
              },
              {
                  "name": "nested_collection",
                  "type": "collection",
                  "id": "000003",
                  "ref": {"steps": [{"type": "relative", "path": "./nested_collection.json"}, {"type": "json"}]}
              }, ...
            ]
        }
    }
}
```


### A collection with a nested collection definition

Collection definitions can be nested.

```jsonc
{
    "ome": {
        "version": "0.x",
        "content": {
            "type": "collection",
            "id": "000001",
            "name": "example",
            "nodes": [
              {
                "name": "raw",
                "id": "000002",
                "type": "multiscale",
                "ref": {"steps": [{"type": "zarr", "path": "./raw"}]}
              },
              {
                "name": "segmentations",
                "id": "000003",
                "type": "collection",
                "nodes": [
                  {
                    "name": "nuclei",
                    "id": "000004",
                    "type": "multiscale",
                    "ref": {"steps": [{"type": "zarr", "path": "./segmentations/nuclei"}]}
                  },
                  {
                    "name": "cells",
                    "id": "000005",
                    "type": "multiscale",
                    "ref": {"steps": [{"type": "zarr", "path": "./segmentations/cells"}]}
                  }
                ]
              }
            ]
        }
    }
}
```


### A collection with a multiscale node definition

A collection definition can contain multiscale node definitions.
The locators of a nested multiscale resolve relative to the metadata document that contains it, here the collection's document.

```jsonc
{
    "ome": {
        "version": "0.x",
        "content": {
            "type": "collection",
            "id": "000001",
            "name": "example",
            "nodes": [
              {
                "name": "raw",
                "id": "000002",
                "type": "multiscale",
                "data": [
                  {
                    "name": "raw_0",
                    "ref": {"steps": [{"type": "zarr", "path": "./raw/0"}]}
                  }
                ],
                "coordinate_transformations": [
                  {
                    "type": "scale",
                    "scale": [1, 1, 1],
                    "input": {"steps": [{"type": "id", "id": "000002"}]},
                    "output": {"steps": [{"type": "id", "id": "000003"}]}
                  }
                ],
                "coordinate_systems": [
                  {
                    "type": "coordinate_system",
                    "id": "000003",
                    "name": "physical",
                    "axes": [...]
                  }
                ]
              }
            ]
        }
    }
}
```

## Requirements

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in [IETF RFC 2119](https://tools.ietf.org/html/rfc2119)

<!--
For the problem(s) solved by this RFC, what constrains the possible solutions?
List other RFCs, or standards (ISO, etc.) which are applicable.
-->


## Stakeholders

<!--
Who has a stake in whether this RFC is accepted?

* Facilitator: The person appointed to shepherd this RFC through the RFC process.
* Reviewers: List people whose vote (+1 or -1) will be taken into consideration by the editor when deciding whether this RFC is accepted or rejected.
  Where applicable, also list the area they are expected to focus on.
  In some cases this section may be initially left blank and stakeholder discovery completed after an initial round of socialization.
  Care should be taken to keep the number of reviewers manageable, although the exact number will depend on the scope of the RFC in question.
* Consulted: List people who should review the RFC, but whose approval is not required.
* Socialization: This section may be used to describe how the design was socialized before advancing to the "Iterate" stage of the RFC process.
  For example: "This RFC was discussed at a working group meetings from 20xx-20yy"
-->

- Visualization developers
- Data management developers
- Image Archives
- Workflow developers

### Socialization
* [Github issue](https://github.com/ome/ngff/issues/31)
* OME-NGFF community meeting April 2024
    * https://docs.google.com/presentation/d/1ANsNdCchmwWR1grhg5-hSrWH5nyPz2QSFYToF56PVc4/edit#slide=id.g2c639a0285f_0_40
* OME meeting 2024 in Dundee
* I2K 2024 in Milan
* OME-NGFF hackathon Zurich 2024
    * https://hackmd.io/OeY6A-ysQQu_NZuG7a-cXQ
* Volume EM GRC Barcelona 2025
* OME-NGFF community meeting June 2025
* OME-NGFF hackathon Zurich 2025
* OME meeting 2026 in Düsseldorf

## Implementation

This RFC has not been implemented yet.

However, several visualization tools already have support for showing multiple images in the same view, see "Prior art and references".
Adopting this new metadata format is achievable with reasonable effort.

It is also expected that programming libraries will support this new metadata format to construct and inspect collections.

<!--
Many RFCs have an "implementation" section which details how the implementation will work.
This section should explain the rough specification changes.
The goal is to give an idea to reviewers about the subsystems that require change and the surface area of those changes.

This knowledge can result in recommendations for alternate approaches that perhaps are idiomatic to the project or result in less packages touched.
Or, it may result in the realization that the proposed solution in this RFC is too complex given the problem.

For the RFC author, typing out the implementation in a high-level often serves as "[rubber duck debugging](https://en.wikipedia.org/wiki/Rubber_duck_debugging)" and you can catch a lot of issues or unknown unknowns prior to writing any real code.
-->


## Drawbacks, risks, alternatives, and unknowns
This RFC adds breaking changes that are neither backwards nor forwards compatible, which presents additional complexity to implementations and users.

Defining a custom format instead of reusing existing validated formats introduces risk of design errors.

### Redundant metadata

This RFC introduces the possibility for redundant metadata that can go out of sync:

- [Consolidated metadata](#rfcs:rfc8:v3:metadata-storage-consolidated) is a cached copy of the metadata documents of a hierarchy and becomes stale when one of them changes.
- A collection can contain a multiscale node definition that describes the same image, i.e. the same Zarr arrays, as a multiscale defined in another metadata document.
  These are two separate nodes, each with its own definition, and their metadata can diverge.

It is the responsibility of implementations to ensure consistency where required.

For reading, implementations SHOULD parse the metadata as available to the implementation from the user-supplied entry point in the OME-Zarr hierarchy.


### New Multiscale/Array metadata

In an effort to unify the existing and new collection types of OME-Zarr, the Multiscale metadata has been changed to use the same Node interface as collections.
Still, it is a specialized node type because of its prevalence and its semantic requirements with regards to the multiscale array objects in its `data` field.
Unlike a `collection`, a `multiscale` node is a leaf node: its `data` field contains multiscale array objects, which are not nodes themselves.
A node type for images that only contain a single resolution level is deferred to a sub-RFC.

These changes are breaking changes to the core of the OME-Zarr specification.

### Open question: ID shorthand for locators

A same-document reference currently needs a full locator object, e.g. `{"steps": [{"type": "id", "id": "000002"}]}`.
It has been proposed ([ome/ngff-rfc8-revisions#82](https://github.com/ome/ngff-rfc8-revisions/pull/82)) to also allow a plain ID string such as `"000002"` in any locator field, as a shorthand for a locator with a single `id` step.

Arguments for the shorthand:

- Simple cases, which make up most of the data, stay short and readable for humans.
- Zarr uses a similar pattern for codecs (`"bytes"` vs. `{"name": "bytes"}`), which implementations normalize during (de)serialization.

Arguments against the shorthand:

- Every locator field gets two forms, which adds branches to parsers (e.g. `def get_location() -> str | Locator`), choices for writers, and "if it is a string … if it is an object …" prose throughout the specification.
- RFC-5 had a similar shorthand for coordinate transformation inputs and outputs and removed it because of the resulting inconsistencies.
- Syntactic sugar at the serialization level makes it harder to model OME-Zarr in schema languages such as LinkML ([ome/ngff#510](https://github.com/ome/ngff/issues/510)).
- The shorthand only helps people who write metadata by hand.
  Many users read `zarr.json` with a plain JSON parser and ad-hoc code instead of an OME-Zarr library; for them, both forms leak into their code.
- Implementations that do not normalize the shorthand away get union types such as `str | Locator` in their APIs, which is awkward in statically typed languages.
- Generic libraries cannot normalize locator fields of extensions they do not know, so code that handles those extensions always sees both forms.
  If the shorthand is adopted, extensions should be able to opt their locator fields out of it.

### Open question: locator object vs. array

A locator is currently an object whose `steps` field holds the array of locator steps, e.g. `"ref": {"steps": [...]}`.
It has been proposed ([ome/ngff-rfc8-revisions#85](https://github.com/ome/ngff-rfc8-revisions/issues/85)) to drop the wrapping object and make the locator the array of steps itself, e.g. `"ref": [...]`.

Arguments for the array form:

- The wrapping object has a single field, so the nesting adds verbosity without adding information.
- Simple cases, such as a single `id` step or a single `zarr` step, become shorter.
- A field that takes several locators would hold an array of arrays, which is unambiguous as long as fields never accept "one locator or an array of locators".

Arguments for the object form:

- A field described as holding a locator, whose value is an array, is likely to confuse readers.
- A field that takes several locators would hold an array of arrays of steps, which is harder to read than an array of locator objects.
- Objects can be extended with further fields later, while arrays cannot.
  Extensions to locators may instead be expressed as new step types or as types that wrap a locator.

The [ID shorthand](#open-question-id-shorthand-for-locators) would make the simplest case short in either form.

<!--
* What are the costs of implementing this proposal?
* What known risks exist?
  What factors may complicate your project?
  Include: security, complexity, compatibility, latency, service immaturity, lack of team expertise, etc.
* What other strategies might solve the same problem?
* What questions still need to be resolved, or details iterated upon, to accept this proposal?
  Your answer to this is likely to evolve as the proposal evolves.
* What parts of the design do you expect to resolve through the RFC process before this gets merged?
* What parts of the design do you expect to resolve through the implementation of this feature before stabilization?
* What related issues do you consider out of scope for this RFC that could be addressed in the future independently of the solution that comes out of this RFC?
-->

## Abandoned Ideas

### RO Crate
Instead of defining a custom collection format for OME-Zarr, existing collection formats, such as RO Crate, could be utilized.

Research Object Crate ("RO Crate") is a standard format that utilizes JSON-LD to define collections of research artifacts as well as their relationships and other metadata.
Utilizing RO Crate for OME-Zarr collections would allow building upon an existing standard that has been validated in the field.
Additionally, it would allow to easily integrate with other research artifacts, such as publications, talks, protocols, etc.

RO Crate imposes very strict requirements around its metadata.
Every key in a metadata object needs to be backed by a well-defined schema.
While very precise, this presents burdens for adding user-defined metadata.

All the metadata in RO Crate is normalized and hierarchies or relationships are maintained via IDs.
This is a common approach in database systems design.
However, it leads to metadata files which are very hard to read by humans.
This practically necessitates the use of libraries to inspect the metadata, which contradicts a design guideline of Zarr and OME-Zarr.

This RFC proposes adopting a simpler collection specification for OME-Zarr.
RO Crate can still be used alongside collections or images to define metadata and integrate with other research objects.

### JSONLD

The RFC explored the possibility of using JSON-LD as the basis for the collection metadata format.
JSON-LD is a W3C standard for linked data that extends JSON with a `@context` mechanism for defining vocabularies, making JSON documents interoperable with semantic web tools.

#### Benefits

JSON-LD is a widely used and well-supported standard with broad tooling support.
It provides a standardized type system via `@type`, which maps types to IRIs for global uniqueness and is backed by standard validation tooling.
It has built-in support for defining and referencing objects via `@id`, with JSON-LD processors understanding which properties are references versus literals.
Extensibility is handled through contexts: custom vocabularies can be published at URLs and reused across documents, which would eliminate the need for a custom prefix registry.
Namespace management via prefixes (e.g., `mobie:grid`) clearly distinguishes custom terms from core terms and prevents naming collisions between organizations extending the format.

The planned approach would have replaced the `type` and `id` fields with `@type` and `@id`, and added a `@context` field inside the `ome` object referencing a versioned context URL (e.g., `https://ngff.openmicroscopy.org/0.x/context.jsonld`).
Custom extensions would define their namespace in the context array, removing the need for a central prefix registry.
Internal references (e.g., for `input`, `output`, `source`) would use proper JSON-LD semantics via context definitions, allowing string values to be interpreted as references to `@id` values.

#### Downsides

The core problem with JSON-LD for this RFC is that it is based on IRIs, which makes path-based references difficult.
Standard JSON-LD linking does not support relative paths (e.g., `./image.zarr`) or file system paths.
It also does not support typed locator steps—distinguishing between `zarr` and `json` steps—that are a central part of this RFC. This would force a hybrid approach where the `ref` locators use JSON-LD syntax (`@type`) but does not conform to JSON-LD semantics.

Such a hybrid approach introduces its own complexity.
Users familiar with JSON-LD would expect standard linking to work, but our custom `ref` locator mechanism is not standard JSON-LD. Generic JSON-LD processors would not understand the custom path mechanism and would not be able to fully process the metadata.
The benefit of reusing existing JSON-LD tooling would thus be largely negated.

To keep complexity manageable, we would need to heavily restrict which parts of JSON-LD are allowed.
This creates a lose-lose situation: JSON-LD experts may be confused by the deviations from standard JSON-LD, while users unfamiliar with JSON-LD would still need to learn both JSON-LD concepts and the OME-NGFF-specific extensions.
The learning curve would be higher than with a purpose-built format, without corresponding benefits in return.

For these reasons, the RFC adopts a simpler custom format and a custom type system which, while somewhat reminiscent of JSON-LD on some aspects (the `extension_manifest` is partially akin to a JSON-LD `@context`), is distinct enough not to mislead users into believing that OME-Zarr JSON files are actually JSON-LD files.

### Custom types identified by prefixed keywords

An initial version of this RFC proposed that third parties could extend the specification by (1) registering an extension prefix into a registry maintained by the community and (2) prepend the registered prefix to any type name they wish to create.

This was abandoned in favour of (1) isolating all extension-specific metadata in separate custom types, (2) mandating that those custom types be identified by a name that is derived from an extension identifier, where the extension itself is declared in the “extension manifest”, and (3) recommending that extension identifiers (and therefore custom type names) be URI-based.
This provides better guarantees against naming conflicts, without a need for a central registry and therefore with less friction.

### Prefixed attribute keys

An initial version of this RFC proposed that third parties could append custom metadata to any node by adding prefixed keys to an `attributes` dictionary carried by every node, where the prefix has been previously registered into a registry maintained by the community (as for custom types, see previous section).

This was abandoned in favour of the [trait](#trait-interface) concept.

### Subtyped node types

An alternative to traits was to specialize nodes through subtypes, e.g. a `PlateCollection`, `WellCollection` or `SceneCollection` that extends `collection` and carries the additional fields directly on the node.
This has the appeal that the node type alone states what a node is, and that mutually exclusive specializations such as plate and well are exclusive by construction.

However, real data often combines independent aspects, e.g. a well whose fields of view form a scene, or a segmentation derived from a remote image.
With subtypes, every such combination needs its own named type, and the number of types grows combinatorially with each new aspect.
Multiple inheritance could avoid naming every combination up front.
But it puts the fields of all parents into one namespace and needs rules for resolving conflicts between parents.
It also still requires a named type per combination, so done properly it ends up close to traits.
A single-inheritance hierarchy, on the other hand, forces arbitrary decisions, such as whether a well is a kind of scene or the other way round, that are hard to change later.

Subtypes also degrade poorly.
A reader that does not know an extension subtype cannot interpret the node at all.
With traits, the node type stays a known core type, so the data can still be traversed and displayed while unknown traits are ignored.
Traits further allow partial support and modular validation: an implementation can support a subset of traits, and each trait is validated against its own schema.
Finally, previous versions of the specification already compose metadata on one group (`multiscales`, `labels`, `omero`), and traits keep that model.

The [trait](#trait-interface) concept is inspired by traits in Rust and comparable to interfaces in Java and extensions in STAC. Node types describe structure (how a node is traversed) and traits describe meaning.
Exclusivity between traits has to be stated explicitly in the trait specifications.
Extensions may still define new node types for structures that the core node types do not cover.


<!--
As RFCs evolve, it is common that there are ideas that are abandoned.
Rather than simply deleting them from the document, you should try to organize them into sections that make it clear they're abandoned while explaining why they were abandoned.

When sharing your RFC with others or having someone look back on your RFC in the future, it is common to walk the same path and fall into the same pitfalls that we've since matured from.
Abandoned ideas are a way to recognize that path and explain the pitfalls and why they were abandoned.

-->

## Prior art and references

### Initial Github issue

Initial discussions started here: https://github.com/ome/ngff/issues/31

### Neuroglancer JSON

See https://neuroglancer-docs.web.app/json/api/index.html

<details>
<summary>JSON example</summary>
Shortened version from https://fafb-ffn1.storage.googleapis.com/landing.html
<pre>
{
  "dimensions": {
    "x": [
      4e-9,
      "m"
    ],
    "y": [
      4e-9,
      "m"
    ],
    "z": [
      4e-8,
      "m"
    ]
  },
  "position": [
    109421.8984375,
    41044.6796875,
    5417
  ],
  "crossSectionScale": 2.1875,
  "projectionOrientation": [
    -0.08939177542924881,
    -0.9848012924194336,
    -0.07470247149467468,
    0.12882165610790253
  ],
  "projectionScale": 27773.019357116023,
  "layers": [
    {
      "type": "image",
      "source": {
        "url": "precomputed://gs://neuroglancer-fafb-data/fafb_v14/fafb_v14_orig"
      },
      "blend": "default",
      "name": "fafb_v14",
      "visible": false
    },
    {
      "type": "image",
      "source": {
        "url": "precomputed://gs://neuroglancer-fafb-data/fafb_v14/fafb_v14_clahe"
      },
      "blend": "default",
      "name": "fafb_v14_clahe"
    },
    {
      "type": "segmentation",
      "source": {
        "url": "precomputed://gs://fafb-ffn1-20190805/segmentation"
      },
      "segments": [
        "710435991"
      ],
      "skeletonRendering": {
        "mode2d": "lines_and_points",
        "mode3d": "lines"
      },
      "name": "fafb-ffn1-20190805"
    },
    ...
  ],
  "showAxisLines": false,
  "showSlices": false,
  "layout": "xy-3d"
}
</pre>
</details>


### MoBIE collections

The MoBIE collection table allows users to specify a collection of images and segmentations (label mask images) and configure their rendering.

Each row in the table corresponds to one (single-channel) image or segmentation.

To open multi-channel images the image URI must be added several times and a `channel` column must be added to specify which channel to load.

One can specify an affine transformation for each image.

One can configure a grid layout to render multiple images side-by-side.

The same image can be opened multiple times, with different rendering settings or different transformations.

- [Example table](https://github.com/mobie/mobie-viewer-fiji/blob/main/src/test/resources/collections/blobs-grid-table.txt)
- [More example tables](https://github.com/mobie/mobie-viewer-fiji/blob/main/src/test/resources/collections)
- [More details](https://mobie.github.io/tutorials/mobie_collection_table.html)


### Webknossos datasource-properties.json
Webknossos uses a JSON format to define "datasets", which is a non-nestable collection of images with some metadata attached.
It mirrors some of the OME-Zarr multiscale metadata for compatibility reasons.

<details>
<summary>JSON example</summary>
<pre>
{
  "id": {
    "name": "l4_sample3",
    "team": ""
  },
  "dataLayers": [
    {
      "name": "color",
      "category": "color",
      "boundingBox": {
        "topLeft": [
          3072,
          3072,
          512
        ],
        "width": 1024,
        "height": 1024,
        "depth": 1024
      },
      "elementClass": "uint8",
      "mags": [
        {
          "mag": [
            1,
            1,
            1
          ],
          "path": "./color/1",
          "axisOrder": {
            "x": 1,
            "y": 2,
            "z": 3,
            "c": 0
          },
          "channelIndex": 0
        },
        {
          "mag": [
            2,
            2,
            1
          ],
          "path": "./color/2-2-1",
          "axisOrder": {
            "x": 1,
            "y": 2,
            "z": 3,
            "c": 0
          },
          "channelIndex": 0
        }
      ],
      "numChannels": 1,
      "dataFormat": "zarr"
    },
    {
      "name": "segmentation",
      "boundingBox": {
        "topLeft": [
          3072,
          3072,
          512
        ],
        "width": 1024,
        "height": 1024,
        "depth": 1024
      },
      "elementClass": "uint32",
      "mags": [
        {
          "mag": [
            1,
            1,
            1
          ],
          "path": "./segmentation/1",
          "axisOrder": {
            "x": 1,
            "y": 2,
            "z": 3,
            "c": 0
          },
          "channelIndex": 0
        },
        {
          "mag": [
            2,
            2,
            1
          ],
          "path": "./segmentation/2-2-1",
          "axisOrder": {
            "x": 1,
            "y": 2,
            "z": 3,
            "c": 0
          },
          "channelIndex": 0
        }
      ],
      "largestSegmentId": 2504697,
      "numChannels": 1,
      "dataFormat": "zarr",
      "category": "segmentation"
    }
  ],
  "scale": {
    "factor": [
      11.24,
      11.24,
      28
    ],
    "unit": "nanometer"
  }
}
</pre>
</details>

### STAC
from the Geo Community https://stacindex.org/ https://stacspec.org/

### Separate declaration and reference keys

Several existing formats use different keys for declaring an object and for referring to it, as the [declarations](#declaration-interface) and [locators](#locator-interface) in this RFC do:

- **[OME-XML](https://www.openmicroscopy.org/Schemas/)** declares objects with an `ID` attribute (e.g. `<Image ID="Image:0">`) and refers to them with dedicated `…Ref` elements (e.g. `<ImageRef ID="Image:0"/>`).
- **[FHIR](https://hl7.org/fhir/references.html)** declares resources with an `id` and refers to them with a `Reference` data type whose `reference` field names the type and ID of the target (e.g. `"reference": "Patient/123"`).
- **[STAC](https://github.com/radiantearth/stac-spec)** declares catalogs, collections and items with an `id` and links between them with link objects that carry an `href` and a `rel` describing the relationship.

### Locators and URL pipelines

The [`Locator` interface](#locator-interface) builds on the [URL pipeline specification](https://github.com/jbms/url-pipeline) by Jeremy Maitin-Shephard ([`jbms`](https://github.com/jbms)).
URL pipelines introduced the core idea: a location is a chain of steps (e.g. `https://…|zip:…|zarr3:…`), each resolved relative to the result of the previous one, and new kinds of steps can be added without changing the syntax.

Chris Barnes ([`clbarnes`](https://github.com/clbarnes)) adapted this idea to OME-Zarr metadata in a [proposal for links and references between OME-Zarr nodes and metadata](https://forum.image.sc/t/2026-ome-zarr-hackathon-zurich-links-references-between-ome-zarr-nodes-and-metadata/123084), made at the 2026 OME-Zarr hackathon in Zurich: the steps become typed JSON objects, and step types are an extension point.

This RFC does not use URL pipelines directly.
Locators are not limited to strings, and JSON is better at expressing structured data, e.g. steps with several fields or fields defined by extensions, which can be validated with JSON Schema.

### BIDS
https://direct.mit.edu/imag/article/doi/10.1162/imag_a_00103/119672/The-Past-Present-and-Future-of-the-Brain-Imaging

https://github.com/bids-standard/bids-specification-pdf-releases/blob/1.10.0/bids-spec.pdf

People worked on getting ome-zarr into BIDS https://github.com/bids-standard/bids-examples/tree/master/micr_XPCTzarr

### OMERO.figure
OMERO.figure uses a JSON file to specify the layout and rendering settings for images, as well as some info on page(s) layout.
Until now, these images are hosted and rendered by OMERO, but support for OME-Zarr images is underway at https://github.com/ome/omero-figure/pull/619.
Here, the OMERO Image ID is replaced by an OME-Zarr URL and rendering happens in the browser.
See [the demo](https://will-moore.github.io/omero-figure/?file=https://gist.githubusercontent.com/will-moore/fe0e260544b46af6e1e523b288fc85bc/raw/30547e61d4d8753ef0016f0a70435f1aafb43c2f/OMERO.figure_NGFF_demo.json).

The OMERO.figure json format is [described here](https://github.com/ome/omero-figure/blob/master/docs/figure_file_format.rst#json-format).

<details>
<summary>JSON example</summary>
Shortened version from https://gist.githubusercontent.com/will-moore/fe0e260544b46af6e1e523b288fc85bc/raw/30547e61d4d8753ef0016f0a70435f1aafb43c2f/OMERO.figure_NGFF_demo.json
<pre>
{
    "panels": [
        {
            "x": 32.776939633609516,
            "y": 299.60384546911166,
            "width": 157,
            "height": 160.5839416058394,
            "zoom": 100,
            "dx": 0,
            "dy": 0,
            "labels": [],
            "deltaT": [],
            "rotation": 0,
            "selected": false,
            "pixel_size_x_symbol": "µm",
            "pixel_size_x_unit": "MICROMETER",
            "rotation_symbol": "°",
            "max_export_dpi": 1000,
            "vertical_flip": false,
            "horizontal_flip": false,
            "imageId": "https://uk1s3.embassy.ebi.ac.uk/idr/zarr/v0.4/idr0062A/6001240.zarr",
            "name": "6001240.zarr",
            "sizeZ": 236,
            "theZ": 118,
            "sizeT": 1,
            "theT": 0,
            "channels": [
                {
                    "active": true,
                    "coefficient": 1,
                    "color": "0000FF",
                    "family": "linear",
                    "inverted": false,
                    "label": "LaminB1",
                    "window": {
                        "end": 1500,
                        "max": 65535,
                        "min": 0,
                        "start": 0
                    }
                },
                {
                    "active": true,
                    "coefficient": 1,
                    "color": "FFFF00",
                    "family": "linear",
                    "inverted": false,
                    "label": "Dapi",
                    "window": {
                        "end": 1500,
                        "max": 65535,
                        "min": 0,
                        "start": 0
                    }
                }
            ],
            "orig_width": 271,
            "orig_height": 275,
            "pixelsType": "uint16",
            "zarr": {
                // consolidate zarr metadata here
            }
        }
    ]
}
</pre>
</details>

### Rust traits

[Traits](#trait-interface), as used in this RFC, were inspired by the [concept of the same name](https://doc.rust-lang.org/book/ch10-02-traits.html) in the Rust programming language.

### Extensions

The design of the [extensibility mechanism](#extensions) was influenced by:

- the [OME-Zarr Extensibility Manifesto](https://incenp.org/notes/2026/ome-zarr-extensibility-manifesto.md), which is itself the result of a discussion that took place in an OME-Zarr hackathon held in Heidelberg in June 2026.
- the [Proposal for a generic extensibility scheme](https://incenp.org/notes/2026/generic-extensibility-scheme.md) – what this RFC calls a “trait” is essentially what that proposal called a “class extension”.

The [`important` flag](#the-important-flag) was partially inspired by the `critical` bit from the Internet profile of X.509 certificates ([RFC 5280 §4.2](https://www.rfc-editor.org/info/rfc5280/#section-4.2)).

### Zarr Extensions & Zarr Conventions

The underlying Zarr format has its own mechanisms to support extensibility.
Specifically, it has a concept of “Zarr Extensions”, formally defined in the [Zarr specification](https://zarr-specs.readthedocs.io/en/latest/v3/core/index.html#extensions), as well as a concept of [“Zarr Conventions”](https://github.com/zarr-conventions/zarr-conventions-spec/tree/v1), a community-driven initiative to allow defining additional and optional metadata attributes.

Briefly, the most important characteristics of the Zarr-level mechanisms are:

* Zarr Extensions
    * can only be used at specification-defined extension points;
    * must be registered into a dedicated GitHub repository prior to being used in any implementation;
    * may be refused registration at the discretion of the Zarr Format Working Group (ZFWG);
    * avoid naming conflicts between independently developed extensions through the aforementioned registration step (no one can register an extension with the same name as a previously registered extension).
* Zarr Conventions
    * can only define new keys in the `attributes` dictionary (or into subdictionaries within the `attributes` dictionary);
    * are only intended for optional, safely ignorable data;
    * do not require any approval and can be freely created by anyone;
    * must be declared in any Zarr file in which they are used through a dedicated top-level `zarr_conventions` dictionary;
    * may be registered into a dedicated GitHub repository;
    * have no mechanisms to avoid naming conflicts between independently developed Zarr Conventions.

Because they are strictly reserved for Zarr-defined extension points, Zarr Extensions were not considered as a possible solution for OME-Zarr extensibility.
Basically, Zarr Extensions are for Zarr-defined extension points and OME-Zarr extensions (as defined in the present RFC) are for OME-Zarr-defined extension points; OME-Zarr extensions do _not_ supersede or replace Zarr Extensions, which MUST still be used whenever one wants to extend a Zarr extension point (for example, defining a new Zarr codec CANNOT be done using an OME-Zarr extension).

Zarr Conventions _were_ considered as a candidate mechanism for OME-Zarr extensibility.
We rejected them for essentially three reasons: (a) there is a considerable misalignment between Zarr Conventions and the desired characterics for OME-Zarr’s extensibility system (outlined in the aforementioned [OME-Zarr Extensibility Manifesto](https://incenp.org/notes/2026/ome-zarr-extensibility-manifesto.md#desired-characteristics-for-a-manageable-extensibility-mechanism)), (b) though it is _not_ listed as a “desired characteristic”, it is our intention that “OME-Zarr extensions” could be used in a broader OME context than just OME-Zarr, which precludes relying on a Zarr-specific mechanism; (c) the stability of the Zarr Conventions specification is unclear, notably as, according to the [governance document](https://github.com/zarr-conventions/zarr-conventions-spec/blob/main/GOVERNANCE.md), the specification of Zarr Conventions can be changed at anytime with the approval of two members of the Zarr Conventions’ “Core Developers Group” (CDG) – we believe that this falls short of the rigorous RFC process used for the OME-Zarr specification.

Regarding point (a) above, the main misalignments were:

**No support for the `important` flag.**
Zarr Conventions are explicitly intended for “safely ignorable” data only, and therefore have no mechanisms allowing an extension to self-declare whether it is in fact “safely ignorable” or not.

**No mechanisms to avoid conflicts between independently developed extensions.**
Each Zarr Convention has a unique identifier (either a UUID or, in the absence of a UUID, a URL), but the identifier only identifies the Zarr Convention itself – it is not used to distinguish the _keys_ that are defined by the convention.
The keys defined by a Zarr Convention are distinguished from keys defined by other Zarr Conventions by either

* a prefix freely chosen by the Zarr Convention’s author, that is prepended to every key;
* moving all the keys in a subdictionary whose name is itself freely chosen by the Zarr Convention’s author.

It is entirely left to the author of any given Zarr Convention to take care of choosing a prefix (or a subdictionary name) that will not conflict with any other Zarr Convention – something that may be difficult, or even impossible, to achieve given that, though a central registry of Zarr Conventions exists:

* registration is not mandatory;
* the registry does not allow to query Zarr Conventions by prefix (the “registry” is merely a list of links to GitHub repositories), meaning a Zarr Convention author wishing to check whether the prefix he was planning to use has not already been used (at least in the Zarr Conventions that have been registered) would have to iterate through the `README.md` of every registered Zarr Conventions – impractical and clearly not scalable.

Furthermore, not only the Zarr Conventions specification does not prevent conflicting prefixes (again, leaving that responsibility to each Zarr Convention author), it is also silent as to what should happen when a naming conflict does occur.

For example, if the creator of a Zarr fileset wants to use two Zarr Conventions that happen to use the same prefix (or the same subdictionary name), it is unclear whether (a) this is simply not possible or (b) the creator is allowed to unilaterally change the prefix (or subdictionary name) of one of the two Conventions so that it does not conflict with the other.
If (b), then this creates a validation problem because the JSON-Schema that the Zarr Convention may provide to allow validating its data will _not_ be aware of the renaming.

(Incidentally the latter point is an illustration of why trying to use prefixes in JSON as a poor man’s namespacing system is generally a bad idea.
Prefixes work as a namespacing system in XML because XML has built-in support for prefixed namespaces; JSON has not.)

In short:

- The Zarr Conventions specification guarantees that any extension has a unique ID (by explicitly mandating the use of a UUID or a URL to identify a Zarr Convention), but does not provide any guarantee that independently developed Zarr Conventions will not conflict with each other, even if they have unique IDs.
- The OME-Zarr extensibility system proposed in this RFC leaves the question of the uniqueness of extension IDs to extension developers (by simply _recommending_, instead of _mandating_, that extension IDs should be identified with URIs), but fully guarantees that any extension can always co-exist with any other extension, as long as they have unique IDs.

Overall, the Zarr Conventions specification seems to have been designed under the optimistic assumption that name conflicts will be infrequent enough that they can safely be left to individual Zarr Conventions’ authors and/or to implementations to deal with.
We believe that a proper extensibility system without mandatory central registration should be designed under the pessimistic assumption that name conflicts will happen all the time.

<!--

Is there any background material that might be helpful when reading this proposal?
For instance, do other operating systems address the same problem this proposal addresses?

Discuss prior art, both the good and the bad, in relation to this proposal.
A few examples of what this can include are:

Does this feature exist in other formats and what experiences has their community had?

Are there any published papers or great posts that discuss this?
If you have some relevant papers to refer to, this can serve as a more detailed theoretical background.

This section is intended to encourage you as an author to think about the lessons from other domains, and provide readers of your RFC with a fuller picture.
If there is no prior art, that is fine - your ideas are interesting to us whether they are brand new or if it is an adaptation from other languages.

Note that while precedent set by other languages is some motivation, it does not on its own motivate an RFC.

-->

## Future possibilities

The collections mechanism is a possibility for extending OME-Zarr in a backwards-compatible manner.

Future additions include:

- Additional node types, such as tables, meshes
- Additional locator step types, such as S3 URLs or files within zip archives
- Additional locator step types that locate objects within a metadata document by their position rather than by ID, e.g. based on [JSON Pointer](https://datatracker.ietf.org/doc/html/rfc6901) or [JSONPath](https://datatracker.ietf.org/doc/html/rfc9535)
- A `source` trait on any node ("derived from"), and a node type for data that is not OME-Zarr (a path, possibly into an archive, and the data's own coordinate systems), so derived images can name what they came from across the format boundary (user stories 3, 9, 11)
- Traits stating the extent of a node per resolution level and whether absent chunks are unwritten or fill, so sparse and sub-region images render correctly (user story 11)
- A rule that a node's `id` is the identifier a provenance record (such as the `provenance:` Zarr convention) uses for it, so that process history and node relationships can be joined (user story 11)

Within the collections proposal, there are also opportunities for standardizing further metadata:

- Rendering state
- Expressing relationships between nodes in a collection

### Extensibility

We welcome the feedback of the community to improve the extensibility system proposed in this RFC, notably (though not only) around the questions raised in the following sub-sections.

#### Revising the `important` flag

In particular:

- is a boolean flag enough, or should we allow for more requirement levels?
- should that flag, when set to `true`, do more than mandating the emission of a warning (for example, should it mandate an application to flatly refuse to keep reading the file)?
- if the flag should do more than mandating the emission of a warning, should it do so at a finer level than at the level of an entire extension (should each custom type defined by an extension have its own `important` flag)?
- is that flag really needed at all?

Of note, RFC-13 [mentions](https://ngff.openmicroscopy.org/rfc/13/#implementation-compatibility) that

> OME-Zarr is expected to use a mechanism (like `must_understand` in Zarr) to distinguish functionality that an implementation must understand from functionality that can safely be ignored.
> When an implementation encounters functionality that it MUST understand but does not support, it MUST fail clearly rather than silently misinterpreting the data.

The `important` flag as proposed does not fully fit the bill of what RFC-13 is expecting, for two reasons:

- the flag can only apply to features introduced through extensions, not through normal editing of the specification;
- the flag has a much “weaker” effect, since it only mandates implementations to _warn_, not _fail_, upon encountering an unsupported extension.

The first point could be moot if it were decided that extensions should in fact be the _only_ way to introduce new features to the specification (as we consider [elsewhere in this RFC](#extensions-as-the-only-evolution-path-for-ome-zarr)).

For the second point, and for what it is worth, the opinion of the authors of this RFC is that mandating implementations to fail upon encountering an unsupported extension marked with `important: true` would give extensions too much power: a single extension that misuses the `important` flag (by marking itself as `important: true` even though the extension is not, in fact, all that important) would be enough to make an OME-Zarr fileset unusable by all implementations that do not specifically support that extension. (Should that happen too often, implementations may ultimately decide that the `important` flag does more harm than good, and stop acting upon it.)

We welcome the feedback of the community on those questions surrounding the `important` flag.

#### Improving traits

**Limiting where specific traits can be used?**
In the current proposal, any custom trait can be used on any node (and more generally on any object that has a `traits` field).
We may consider a system (to be designed) allowing to express formal constraints about which trait can be used on which object.

However, such a system would run into the fundamental problem that both the list of trait types and the list of objects that can accept traits are open-ended.
New traits and new trait-accepting objects can be introduced at any time by new extensions.
Therefore, any constraint like “this trait can only be used on the following types of nodes” would mean (if expressed in a formal, enforceable manner) that the trait would be unusable on any new node type defined by an extension that was created later than the trait, until the trait itself is updated (maybe through a new version of the extension that defines it) to explicitly amend the constraint.
In effect, this would drastically reduce the _composability_ of extensions, which we see as a key aspect of the entire “trait” concept.

So at the time being, we are favouring _informal guidance_ over _formal constraints_.
That is, the human-readable description of a trait type (in the documentation of the extension that defines it) should mention whether the trait only makes sense on certain types of objects (at least among the objects that are known at the time the trait is defined), so that OME-Zarr writers supporting that extension can avoid writing a misplaced trait in the first place.
For OME-Zarr readers, when a trait is misplaced, then either:

- they don’t explicitly support the extension (and therefore don’t know about the trait), so they will simply ignore-but-preserve the misplaced trait (as for any other unsupported trait);
- they do explicitly support the extension, in which case they will know on which type of objects to look for it, and may simply ignore-but-preserve it whenever it is found at an unexpected place.

See the [corresponding discussion on GitHub](https://github.com/ome/ngff-rfc8-revisions/issues/80).

#### Defining an extension management strategy.

The present RFC is deliberately silent on the issue on _how_ extensions will be managed by the community – it merely defines the extensibility system and states that, on a technical level, anyone can create an extension.

Future RFCs may define a strategy for the community to actually manage the extensions – which will be required to avoid, as much as possible, the uncontrolled proliferation of possibly redundant extensions.

#### Extension designers will need reusable schemas for common structures

Extensions are required to come with at least one schema (currently either in JSON Schema or in LinkML) formally describing the custom type(s) that they provide.

For that requirement to be practical, the specification will need to provide reusable schemas describing the common types of objects used throughout the specification and that extension designers might want to build upon.

For example, if a custom trait needs to be able to, among other things, reference nodes from anywhere in the OME-Zarr fileset, we would very much want that trait to reuse the [Locator interface](#locator-interface) proposed in this same RFC (which is intended to be the standard way of referencing nodes throughout the OME-Zarr specification), rather than designing its own referencing system.
This means that the schema(s) accompanying the extension that defines this trait must be able to formally state that the expected value of one of the fields in the trait should be an object conforming to said Locator interface.
And in turn, we would very much prefer if the schema(s) could simply _re-use_ an existing schema describing the Locator interface (through whatever reuse mechanism is available for the schema language considered, e.g. `$ref` for JSON Schema and `imports:` for LinkML), rather than having to provide its own formal definition of it.

### The role of extensions in post-1.0 OME-Zarr

#### Promoting an extension to the specification

One scenario that the extensibility system proposed in this RFC explicitly wants to support is the case of an extension that may have been developed independently of the OME-Zarr specification, but that the community agrees is useful and well-designed enough that it should become part of the next version of the specification.

This is often referred to as “promoting an extension to core” (or “core promotion” or any similar expression).
Extensions that have been thusly “promoted” may also be referred to “official extensions”.

Supporting that scenario must obey two constraints:

(A) Promoting an extension to core must not invalidate any OME-Zarr fileset that has been using that extension since before its promotion.

(B) OME-Zarr implementations that were written before the promotion must still recognise the extension as such.

The extensibility system meets those constraints by purposefully not making any distinction between a “normal” extension and a “promoted” or “official” extension.
On a technical level, a promoted/official extension is exactly the same thing as any other extension.
It is simply an extension that the specification explicitly calls out as one that implementations should support.

Therefore, “promoting an extension to core” is nothing more than adding, in a new version of the specification (and through the normal editorial process, i.e. RFCs), a statement that implementations SHOULD explicitly support that particular extension.

> In theory, the requirement level for a particular extension could be a “MUST”, for an extension that is considered especially important, but we would probably want to avoid that most of the time.
> Of note, there would be no point for the requirement level to be a “MAY”, since implementations are always free to explicitly support any extension they want – they don’t need the permission of the specification to do that.

Once promoted, the extension must still be treated as an extension for all purposes.
Notably, it must still be listed in the [extension manifest](#extension-manifest) – this is for the benefit of readers compliant with a previous version of the specification (before the extension was promoted).

#### Promotion as a new extension

An alternative scenario to the one above is the case where the extension is initially thought to be useful enough and well-designed enough to warrant a promotion to core, but where the community later realises (maybe during the RFC review process) that the extension could benefit from some improvement before it is promoted (e.g., maybe the extension, as proposed, does not handle some corner cases).

If the requested improvements do not require any breaking changes, then promotion can occur as in the normal case: the extension is promoted simply by listing it as an extension that should be supported in a new version of the specification.

If, however, breaking changes are needed to bring the extension to a state where the community would accept it as an official extension, then the extension cannot be promoted under its original ID. In effect, a _new_ extension has to be created (with a distinct ID), that integrates the community-requested improvements from the start.
This is in line with the [recommended versioning policy for extensions](#versioning-of-extensions).

This does not violate the constraint that promotion to core must not invalidate pre-existing data, because the original, “un-promoted” extension still exists under its original ID, and implementations that used to support it can still support it alongside the new, promoted version.

#### Extensions as the only evolution path for OME-Zarr?

The availability of the extension system opens an interesting possibility that will have to be discussed along the road towards OME-Zarr 1.0 and beyond.

[RFC-13](https://ngff.openmicroscopy.org/rfc/13/) clearly states that _forward compatibility_ is an aim of OME-Zarr 1.0 (more generally, that OME-Zarr _X.Y_ should be forward-compatible with any version _X.Y+n_).
That is, an implementation written to be compliant with OME-Zarr 1.0 should be able to read a OME-Zarr _1.n_ fileset without needing to be explicitly updated to reflect the changes introduced in version _1.n_ – though it will of course ignore any _1.n_-specific data.

Not taking extensions into account, the only way to achieve that is to (1) restrict what minor versions of the specification are allowed to change so that they can only _add_ new things (e.g. new fields, new allowed enum values), never _remove_ anything or _change the meaning_ of anything; and (2) mandate that implementations must not treat the presence of unknown things as an error, but instead silently ignore them.

Extensions now provide another way of adding features while preserving forward-compatibility, raising the question of whether extensions should be the only way of making the specification evolve once version 1.0 is out.

This would mean that new features could _only_ be introduced to the specification as extensions providing new types to 1.0-defined extension points, and that minor versions of the specification would basically be nothing more than the text of version 1.0 plus a list of promoted extensions.

We are not, at this point, advocating for this path.
We merely highlight it as a possibility to consider.

<!--
Think about what the natural extension and evolution of your proposal would be and how it would affect the specification and project as a whole in a holistic way.
Try to use this section as a tool to more fully consider all possible interactions with the project in your proposal.
Also consider how this all fits into the roadmap for the project and of the relevant sub-team.

This is also a good place to "dump ideas", if they are out of scope for the RFC you are writing but otherwise related.
If you have tried and cannot think of any future possibilities, you may simply state that you cannot think of anything.

Note that having something written down in the future-possibilities section is not a reason to accept the current or a future RFC; such notes should be in the section on motivation or rationale in this or subsequent RFCs.
The section merely provides additional information.

-->

## Performance

**Multiple requests to collect metadata.**
Assembling a collection from node references requires one metadata request per referenced node (fetching the `zarr.json` of each referenced Zarr group or the standalone JSON file).
For large collections or high-latency storage backends (e.g. S3, HTTP), this can result in significant startup latency.
Implementations MAY mitigate this by fetching node metadata in parallel and SHOULD consider caching resolved node metadata.
Writers MAY additionally use Zarr consolidated metadata to bundle the `zarr.json` documents of referenced nodes into the root group, so that readers can load the whole tree in one request (see [Consolidated metadata](#rfcs:rfc8:v3:metadata-storage-consolidated)).
The individual `zarr.json` files remain the source of truth.

<!--
What impact will this proposal have on performance?
What benchmarks should we create to evaluate the proposal?
To evaluate the implementation?
Which of those benchmarks should we monitor on an ongoing basis?

Do you expect any (speed / memory)?
How will you confirm?

There should be microbenchmarks.
Are there?

There should be end-to-end tests and benchmarks.
If there are not (since this is still a design), how will you track that these will be created?

-->

## Compatibility

### Backwards compatible

The v1.0 goal is to replace the existing labels, HCS and bioformats2raw.layout structures with the new extensibility framework.
Expressing these data using RFC-8 extensibility framework will be discussed in topic-specific sub-RFCs.
See the "Features deferred to subsequent sub-RFC” section for details.

### Forward compatible
Existing implementations need to be updated to be able to understand the new collection objects.

<!--
How does this proposal affect backwards and forwards compatibility?

Does it restrict existing assumptions or remove existing restrictions?

How are implementations expected to handle these changes?

-->

## Testing

As part of the changes to the OME-Zarr specification, JSON schema files will be provided that can be used to validate collections metadata.
Additional link checkers can be used to verify the existence and validity of nodes.

<!--
How will you test your feature?
A typical testing strategy involves unit, integration, and end-to-end tests.
Are our existing test frameworks and infrastructure sufficient to support these tests or does this proposal require additional investment in those areas?

If your proposal defines a contract implemented by other people, how will those people test that they have implemented the contract correctly?
Consider, for example, creating a conformance test suite for this purpose.

-->

## Tutorials and Examples

<!--

It is strongly recommended to provide as many examples as possible of what both users and developers can expect if the RFC were to be accepted.
Sample data should be shared publicly.
If longer-term is not available, contact the **Editors** for assistance.

-->

## Additional considerations

<!--
Most RFCs will not need to consider all the following issues.
They are included here as a checklist
-->

### Security

This proposal allows collection metadata to reference other metadata documents through `ref` locators.
The core of this RFC only defines locator steps that resolve relative paths, which introduces the security considerations below that implementations MUST address.

**Path traversal.**
Relative paths (e.g. `../../sensitive/data`) may be used to reference files outside the intended storage scope.
Implementations SHOULD restrict resolution to an expected root directory or storage namespace.
Implementations that do so MUST NOT follow paths that escape it without explicit user consent.

**Resource exhaustion.**
Cyclic or very deeply nested paths may cause implementations to issue an unbounded number of requests.
Implementations MUST detect cycles as described in [Locator resolution](#rfcs:rfc8:v3:locator-interface-resolution) and MAY limit the depth to which they resolve nested locators.

<!--
What impact will this proposal have on security?
Does the proposal require a security review?

A good starting point is to think about how the system might encounter untrusted inputs and how those inputs might be used to manipulate the system.
From there, consider how known classes of vulnerabilities might apply to the system and what tools and techniques can be applied to avoid those vulnerabilities.
-->

<!--
### Privacy

What impact will this proposal have on privacy?
Does the proposal require a privacy review?

A good starting point is to think about how user data might be collected, stored, or processed by your system.
From there, consider the lifecycle of such data and any data protection techniques that may be employed.
-->


<!--

### UI/UX

If there are user- or frontend-impacting changes by this RFC, it is important to have a "UI/UX" section.
User-impacting changes might include changes in how images will be rendered.
Frontend-impacting changes might include the need to perform additional preprocessing of inputs before displaying to users.

This section is effectively the "implementation" section for the user experience.
The goal is to explain the changes necessary, any impacts to backwards compatibility, any impacts to normal workflow, etc.

As a reviewer, this section should be checked to see if the proposed changes feel like the rest of the ecosystem.
Further, if the breaking changes are intolerable or there is a way to make a change while preserving compatibility, that should be explored.

-->

## Changelog

| Date | Description | Link |
| - | - | - |
| 2026-06-03 | RFC assigned and published ([v0](rfcs:rfc8:version0)) | [ome/ngff#343](https://github.com/ome/ngff/pull/343) |
| 2026-08-25 | Restructured for readability ([v1](rfcs:rfc8:version1)) | [ome/ngff#588](https://github.com/ome/ngff/pull/588) |
| 2026-10-19 | [Comment 1](rfcs:rfc8:comment1) (J. Nunez-Iglesias) | [ome/ngff#632](https://github.com/ome/ngff/pull/632) |
| 2026-10-19 | [Comment 2](rfcs:rfc8:comment2) (B. Best) | [ome/ngff#627](https://github.com/ome/ngff/pull/627) |
| 2026-11-01 | [Comment 3](rfcs:rfc8:comment3) (C. Bevilacqua) | [ome/ngff#647](https://github.com/ome/ngff/pull/647) |
| 2026-11-17 | Revised in response to the first round of comments ([v2](rfcs:rfc8:version2)) | [ome/ngff#667](https://github.com/ome/ngff/pull/667) |
| 2026-12-18 | Revised after v2, including the snake_case naming rules of RFC-15 ([v3](rfcs:rfc8:version3), see [Changes from v2 to v3](#changes-from-v2-to-v3)) | [ome/ngff#711](https://github.com/ome/ngff/pull/711) |

### Changes from v0 to v1

v1 restructured the document for readability, without changing the proposal.
The RFC was renamed to "Collections and Extensibility", the Overview and Background were rewritten, and the content was regrouped into building blocks, abstract structure, core classes and a single Extensions section, followed by the user stories and examples.

### Changes from v1 to v2

v2 addresses the first round of comments, Damien Goutte-Gattat's extensibility proposal and [Comment 2](rfcs:rfc8:comment2).

| Area | v1 | v2 |
| - | - | - |
| Node types | `collection`, `multiscale`, `singlescale` | `collection`, `multiscale`. `singlescale` is deferred to a sub-RFC. |
| Type-specific metadata | `attributes` dictionary | `traits` list of typed objects |
| Free-form metadata | `attributes` | Removed. Everything beyond the node fields is a trait. |
| Extensions | Prefixed names (`myorg:foo`) | URI-based types, declared in an `extensionManifest` on the root node |
| Type tiers | — | Built-in types are core (MUST), recommended (SHOULD) or optional (MAY); custom types start as optional |
| IDs | Optional on nodes, unique per document | Required on every declaration, unique per document, restricted character set, UUIDv7 recommended if UUIDs are used |
| Names | Required, unique within the collection | Optional, not required to be unique |
| `version` | Required on a node used as the root of the `ome` key | Required on the root node only; listed in the node schemas |
| References | `{"id": …}` | `{"type": …, "ref": …}` with an optional `path`, or a plain ID string where the field fixes the target type |
| Paths | `{"type": "zarr", "path": …}` | `{"type": "zarr", "format": "relative", "href": …}` |
| Multiscale layout | `singlescale` child nodes | `data` list of multiscale array objects with `downsamplingTransformations` |
| Consolidated metadata | — | Non-normative section: an optional cache for IO performance |
| HCS, labels, `bioformats2raw.layout`, remote references, snake_case, singlescale, legacy multiscales | In RFC-8 or not covered | Deferred to sub-RFCs |

v2 also:

- Defines the extension manifest, extension schemas (JSON Schema or LinkML) and the `mustUnderstand` flag (later renamed to `important`).
- Adds rules for path resolution, including cycle detection.
- Adds user story 11 (training crops), new prior art and abandoned ideas, and future work on extensibility.
- Adds Damien Goutte-Gattat, Draga Doncila Pop and Juan Nunez-Iglesias as co-authors.

### Changes from v2 to v3

- Separates the document-level fields from the node: `version`, `extension_manifest` and document-level `traits` live in the [OME-Zarr envelope](#ome-zarr-envelope), which holds the content node in its `content` field.
- Replaces the reference and path forms of v2 with [locators](#locator-interface): objects whose `steps` hold `relative`, `zarr`, `json` and `id` steps.
  Locator steps are an extension point, and custom step types may produce other results.
  The plain ID string shorthand of v2 is removed and listed as an open question.
- Splits nodes into [node definitions and node references](#node-definitions-and-node-references).
  A node reference has its own `id`, and its `name` and `traits` apply in the context of the referencing collection.
  It can locate a node in the same or another document, also through a chain of node references.
  Collections can contain node definitions of any node type.
- Defines the terms interface, type and extension point, and titles type sections by type and interface, e.g. "`multiscale` Node type".
- Rewrites the [Extensions](#extensions) section.
  Custom type names are `<extension ID>#<local name>`, and extension IDs only need to be unique within a manifest (URIs are recommended).
  It lists the extension points, defines default rules for [unsupported custom types](#unsupported-custom-types) and adds recommendations for extension designers.
  The desired characteristics now live in the external Extensibility Manifesto.
- Aligns multiscale coordinate transformations with the 0.6 specification: one transformation maps the multiscale to its intrinsic coordinate system, and further transformations relate the intrinsic coordinate system to other coordinate systems of the multiscale.
  `data` is ordered from the highest to the lowest resolution, and every resolution level needs a `ref`.
- Adopts the snake_case naming rules of [RFC-15](../../../15/index.md).
- A `traits` array MUST NOT contain more than one trait of the same `type`, so that a trait of a node reference replaces exactly one trait of the referenced node.
