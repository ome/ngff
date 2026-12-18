---
authors:
  - name: Tiago Lubiana
    github: lubianat
    affiliation: German BioImaging e.V.
    role: Corresponding Author
    date: "2026-12-11"
  - name: Wouter
    role: Co-author
    date: "2026-12-11"
  - name: Tomaz
    role: Co-author
    date: "2026-12-11"
manual_status: D1
status_note: under preparation
description: Channel-level metadata
date: "2026-12-11"
---

# RFC-7: Channel-Level Metadata

(rfcs:rfc7)=

Identify individual channels (and elements of other axes) and attach metadata to them.

## Status

This RFC is a draft.

```{rfc-status}
```

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be
interpreted as described in [IETF RFC 2119](https://tools.ietf.org/html/rfc2119).

## Overview

This RFC provides mechanisms to (1) identify individual channels in a multiscale image and (2) attach different kinds of metadata to individual channels.
It exemplifies the latter with two traits: a pilot "biochemical metadata" trait, and a `color_image` trait that marks a set of channels as the components of one RGB image.

In the process, it creates more general affordances for identifying and attaching metadata to elements of other kinds of axes: single indices along an axis, or combinations of indices across several axes (e.g. a timepoint, or a channel×timepoint pair).
For example, it describes how to attach timestamps to elements of a time axis, or normalization statistics to a pair of time and channel axes.

## Background

Up to OME-Zarr 0.6, the metadata model was based upon the 2-5D multiscale image.
The design entailed three kinds of axes: space (x, y and optionally z), time (t) and channel (c).
The channel axis captured the different facets of the image: different signal sources that can be overlaid in a viewer.

In fluorescence microscopy, each channel often corresponds to a different fluorophore, which in turn labels a particular biological entity.
Researchers expect consistent displays of color and contrast.
Reusers (human scientists and AI agents alike) benefit from rich provenance metadata ("which protein is being imaged here?").

In OME-Zarr, an axis of type `channel` can carry information about many kinds of signal.
Furthermore, other types of axes can benefit from a standard way to attach metadata to individual indices.
For example, richer metadata for the time axis would identify key moments in data acquisition ("there was a laser ablation at this point in time").

Given all of this, we found the need to define a standard way to reference elements of axes, and to provide the minimal interoperability building blocks for the common needs of OME-Zarr users.

## Proposal

### Glossary

Axis
: One dimension of a multiscale image. Axes have types such as `space`, `time` and `channel`.

Channel
: One index along an axis of type `channel`. A channel usually represents one signal source, such as one fluorophore.

Implicit unary axis
: An axis of size 1 that the array does not store, such as the single channel of a `[y, x]` image. It is referenced with `referenced_axes: []`.

Referenced axes
: The axes that an Axis Elements object describes, listed in `referenced_axes`.

Element
: One index along the referenced axes, or one combination of indices when several axes are listed, such as one channel or one channel×timepoint pair. All indices count along the highest-resolution array.

Axis Elements object
: An entry in the `axis_elements` array of a multiscale's intrinsic coordinate system. It declares IDs for elements, inspired by xarray's coordinates.

Trait
: A metadata object that attaches meaning to elements or whole Axis Elements objects by referencing their IDs, such as `biochemical_metadata` or `color_image`. See [RFC-8](rfcs:rfc8:abstract-structure-traits).

Locator
: A pointer to an object, following the [RFC-8 `Locator` interface](rfcs:rfc8:locator-interface).

### Proposal (short form)

The [Extended proposal](#extended-proposal) gives the full definitions, and worked examples of how the channel referencing mechanism extends to other kinds of axes.

#### 1. Identifying channels

The intrinsic coordinate system of a multiscale MAY have an `axis_elements` array. Each entry gives IDs to the elements of one or more axes, here the channels:

```
"axis_elements": [
  {
    "type": "axis_elements",
    "id": "b167dcde",
    "referenced_axes": ["c"],
    "elements": [
      {"type": "channel", "id": "e5ffac50", "name": "DAPI"},
      {"type": "channel", "id": "01bd1e89", "name": "Lamin B1"}
    ]
  }
]

```

* Elements carry only `type`, `id` and `name`. All other metadata lives in traits that reference elements by ID.

* A `referenced_axes` list with several axes refers to combinations of indices, such as a channel×timepoint pair.

#### 2. Referencing elements

Traits and extensions can refer to elements or to the set of referenced axes as a whole. For example, a trait may attach metadata to a channel by referencing its ID.

#### 3. Biochemical metadata

The built-in `biochemical_metadata` trait says what each channel is.  Each entry in `channel_info` lists `entities`. Every entity has a `name`, and can have an optional `role` and `external_ids`.

The current roles are: `signal`, `target` and `observed-entity`

```
{
  "type": "biochemical_metadata",
  "channel_info": [
    {
      "channel_ref": {"steps": [{"type": "id", "id": "e5ffac50"}]},
      "entities": [
        {"name": "DAPI", "role": "signal", "external_ids": ["CHEBI:51231"]},
        {"name": "nucleus", "role": "observed-entity", "external_ids": ["GO:0005634"]}
      ]
    },
    {
      "channel_ref": {"steps": [{"type": "id", "id": "01bd1e89"}]},
      "entities": [
        {"name": "Alexa Fluor 555", "role": "signal"},
        {"name": "Lamin B1", "role": "target", "external_ids": ["uniprot:P20700"]},
        {"name": "nuclear lamina", "role": "observed-entity", "external_ids": ["GO:0005652"]}
      ]
    }
  ]
}

```

#### 4. Color images

The built-in `color_image` trait states that three channels together form one RGB image, so that readers can show it in true color. Each entry of its `images` list maps `R`, `G` and `B` to channels and can name the color space. It may be extended to support ICC profiles in the future.


```json
{
  "type": "color_image",
  "images": [
    {
      "model": "multi-channel-RGB",
      "components": {
        "R": {"steps": [{"type": "id", "id": "a1f03c27"}]},
        "G": {"steps": [{"type": "id", "id": "5e9b21d4"}]},
        "B": {"steps": [{"type": "id", "id": "c07d8e19"}]}
      },
      "color_space": "srgb"
    }
  ]
}

```


See [Color images](#color-images) for the full definition.

## Requirements
These are the requirements that were considered when evaluating alternative designs and strategies.

The mechanism for attaching channel-level metadata:

- MUST uniquely identify each channel element by ID within a JSON document.
- MUST follow the ID, name and reference conventions of RFC-8.
- MUST NOT conflict with scenes and coordinate transformations. References from other coordinate systems resolve against the intrinsic coordinate system of the multiscale. Interactions between transformations and discrete axes are left to RFC-5 and its successors.
- MUST NOT preclude encoding channels in a struct dtype in the future.
- MUST support implicit unary axes (e.g. the single channel of a `[y, x]` image).
- MUST NOT introduce breaking changes if this RFC is finalized too late in the OME-Zarr 1.0 roadmap.
- SHOULD apply to other kinds of axes.
- SHOULD allow metadata keyed on combinations of elements from several axes (e.g. time×channel).
- MAY allow globally unique channel identifiers.
- MAY increase alignment with the xarray labeled-array model.

The biochemical metadata extension:

- MUST attach biochemical meaning to individual channels.
- MUST be extensible to complex scenarios (e.g. FRET, SNAP/Halo tags, cell-specific genetically encoded sensors). See [Complex scenarios](#complex-scenarios) for worked examples.
- SHOULD describe the chemical entities producing the signal (e.g. fluorophores).
- SHOULD describe the biological entities the signal targets (e.g. protein, organelle, process).
- SHOULD support ontology and database identifiers for these entities.
- SHOULD allow clean conversion of data recorded using the Dynamic Cell Atlas and Optical Pooled Screens specifications.
- MAY describe relations between entities (e.g. DAPI stains nuclei).

In addition, the RFC MAY provide schemas with fields covering known needs for provenance metadata related to key channel types.

Explicitly out of scope:

- *Rendering settings*: `omero`-equivalent or richer rendering metadata is deferred to a separate RFC.
- *Acquisition parameters*: a comprehensive treatment (the OME Model and beyond) is deferred to future work, aligned with [QUAREP-LiMi](https://quarep.org).
- *Channel statistics schemas*: this RFC provides the mechanism to attach statistics to elements of axes (e.g. normalization per timepoint×channel), but does not define their schemas.
- *ID collisions* when merging or concatenating images. Writers MAY use UUIDs to avoid them.

## Stakeholders

- Bioimage analysts.
- Bioimage archives, particularly for the biochemical metadata extension.
- Microscope vendors and acquisition software with channel metadata.
- Generally, the stakeholders who took part in the socialization instances below.

### Socialization

- GitHub issue [ome/ngff#580](https://github.com/ome/ngff/issues/580).
- 2026 OME-Zarr Hackathon in Zurich.

## Implementation

* See LLM-driven example implementations in Vizarr and the validator at [https://tiago.bio.br/rfc7-example](https://tiago.bio.br/rfc7-example)

## Drawbacks, risks, alternatives, and unknowns (Recommended Header)

### What are the costs of implementing this proposal?

It adds complexity to the specification. Readers have costs to resolve channels by reference instead of index. Writers have costs to generate IDs and maintain them when subsetting or reordering axes.

We consider that the long-term benefits of a standard way to attach metadata to channels outweigh the costs of implementation.

### What other strategies might solve the same problem?

We could add the metadata directly to axes. This would not work, however, when an implicit unary axis is present (e.g. the single channel of a `[y, x]` image). It would also not work for combinations of axes (e.g. time×channel).

We could tackle "channel" as a single conceptual block, and include rendering and acquisition settings. This would, though, be less modular than have extensions annotate channel elements.

We could keep referring to channels by their indices, the status quo. This was frowned upon by being somewhat brittle and error-prone.

#### For RGB / color image data

We could have a single channel element for an RGB image, instead of three channel elements for the R, G and B components. This would require a struct dtype, which is not widely supported in Zarr implementations. It could be added in a future RFC without breaking changes.

### What questions still need to be resolved, or details iterated upon, to accept this proposal? Your answer to this is likely to evolve as the proposal evolves.

RFC-8 and other interacting RFCs are still under discussion/refinement. The exact implementation details may be changed considerably.

In particular, the governance and maintenance of extensions and traits is still to be consolidated.

### Unknowns and open questions

While the biochemical metadata extension is aligned with the Dynamic Cell Atlas and Optical Pooled Screens specifications, it is not yet clear whether it will be sufficient or practical for other use cases. We welcome feedback from the community.


## Prior art

### Xarray

The [xarray](https://xarray.pydata.org/) library for labeled arrays has a concept of coordinates that is somewhat similar to the `axis_elements` block proposed here. It was mentioned multiple times in the RFC [scoping issue](https://github.com/ome/ngff/issues/580).

### Optical Pooled Screen Data Standard 0.1.0

The [OPS data standard](https://github.com/chanzuckerberg/ops-schema/blob/main/standards/ops/0.1.0/zarr-images.md) (see also [ome/ngff#687](https://github.com/ome/ngff/pull/687)) defines, among others:

| Metadata key | Required | Description |
| - | - | - |
| `channels_metadata[].name` | REQUIRED | Channel name |
| `channels_metadata[].fluorophore` | OPTIONAL | Fluorophore name |

### Dynamic Cell Atlas specification

Biohub's Dynamic Cell Atlas specification outlines a way to encode and share both biological metadata and normalization statistics related to channels:

- [Channel metadata](https://chanzuckerberg.github.io/dynamic-cell-atlas-specs/v0.2/channel-metadata.html)
- [Normalization statistics](https://chanzuckerberg.github.io/dynamic-cell-atlas-specs/v0.2/normalization-statistics.html)

### Cell Painting Gallery metadata

- [Harmonized ontology](https://github.com/broadinstitute/cellpainting-gallery-metadata/blob/main/harmonized_ontology.json)

### `omero` transitional metadata

- [OME-Zarr 0.5](https://ngff.openmicroscopy.org/specifications/0.5/index.html#omero-metadata-transitional)
- [OME-Zarr 0.6](https://ngff.openmicroscopy.org/specifications/0.6/index.html#omero-metadata-transitional)

### User stories

See the [RFC-7 user stories](https://german-bioimaging.github.io/ome-zarr-stories/?rfc=RFC-7).

## Future possibilities

Traits and extensions that build upon this functionality are expected.

## Compatibility

This proposal is for OME-Zarr 1.0, which already introduces several breaking changes.

It discourages, but does not forbid, referencing channels by index, the current practice.
In that sense, it is not breaking.

New binding fields would need to be introduced through future RFCs as compatible minor additions, likely requiring minor OME-Zarr releases as per [RFC-13](rfcs:rfc13).

## Tutorials and Examples

- [lubianat/rfc7-example](https://github.com/lubianat/rfc7-example)

## Extended proposal

### The `axis_elements` block

We propose an `axis_elements` block in the `ome` metadata, inside the `coordinate_system` Declaration type.

#### `coordinate_system` Declaration type

> [!NOTE]
> We welcome reviewer feedback on whether to have the "axis_elements" object as an independent trait
> In that case, it would reference the intrinsic coordinate system


The [RFC-8 `coordinate_system` Declaration type](rfcs:rfc8:coordinate-system) gains one row:

| `"axis_elements"` | array of Axis Elements objects | no | Value MUST be an array of Axis Elements objects, as defined below. MUST NOT be present in coordinate systems other than the intrinsic coordinate system of a multiscale. |

#### Axis Elements object

Axis Elements objects conform to the [RFC-8 `Declaration` interface](rfcs:rfc8:declaration-interface).

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be `"axis_elements"`. |
| `"id"` | string | yes | MUST follow the RFC-8 ID rules and be unique within the document. |
| `"name"` | string | no | Non-empty, human-readable. |
| `"referenced_axes"` | array of strings | yes | Each value MUST be the name of an axis in the enclosing coordinate system. Values MUST NOT repeat. An empty array refers to an implicit unary axis. |
| `"elements"` | array of Element objects | no | Laid out over the binding as defined below. |

Rules:

- An `axis_elements` field MUST only appear in the intrinsic coordinate system of a multiscale. Other coordinate systems (e.g. outputs of coordinate transformations, scenes) MUST NOT declare it. They refer to elements in the multiscale's coordinate system through references.
- Axis sizes, and all indices, refer to the highest-resolution array of the multiscale (the first entry of the data array).
- An element MUST NOT have more than one ID. Two Axis Elements objects that list `elements` MUST NOT reference the same set of axes, regardless of their order.
- Axis Elements objects MAY contain fields not defined here (e.g. future binding fields).

> [!NOTE]
> Relaxing a MUST into a SHOULD is backwards-compatible change.
> This means that in a minor version after 1.0, we can allow referencing other coordinate systems, should we need it.

> [!NOTE]
> Fields not defined here can be used, for example, to attach metadata to a struct data type in a backwards-compatible format.

#### Element object

An element is one index, or one combination of indices, along the axes listed in `referenced_axes`.
Element objects conform to the [RFC-8 `Declaration` interface](rfcs:rfc8:declaration-interface).

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | The kind of element. This RFC defines `"channel"` (elements of an axis of type `channel`) and `"element"` (any other binding, including combinations of axes). |
| `"id"` | string | yes | MUST follow the RFC-8 ID rules and be unique within the document. |
| `"name"` | string | no | Non-empty, human-readable. |

When `referenced_axes` is empty, `type` MAY be `"channel"` or `"element"`.
It MUST NOT be `"channel"` if the image has an axis of type `channel`.

Element objects MUST NOT contain fields other than those listed above.
Metadata about elements MUST be expressed in traits that reference elements by `id`.

#### Type tiers

As required by [RFC-8](rfcs:rfc8:type-tiers), this RFC states the tier of each type it defines:

> [!NOTE]
> Should the tier be "recommended" or "core" for each? Opinions are welcome.

| Type name | Type of… | Tier |
| - | - | - |
| `axis_elements` | Declaration (Axis Elements object) | Recommended type |
| `channel` | Declaration (Element object) | Recommended type |
| `element` | Declaration (Element object) | Recommended type |
| `color_image` | Trait | Recommended type |
| `biochemical_metadata` | Trait | Optional type |

> [!NOTE]
> The Axis object already defines a type `"channel" for a different kind of object, namely the axis holding channels
> Opinions are welcome on how to resolve this naming conflict, including whether to resolve it at all.
> A solution would be changing the Axes type to `"channels"`, but that would be a breaking change.


#### Binding

The `referenced_axes` field binds an Axis Elements object to the axes it describes.

> [!NOTE]
> Future RFCs may define other binding fields and relax this requirement accordingly.

#### How elements map onto `referenced_axes`

| `referenced_axes` | Number of elements (when listed) | Element `i` describes |
| - | - | - |
| `[]` | exactly 1 | the implicit unary axis, i.e. the whole image (e.g. the single channel of a `[y, x]` image) |
| `["c"]` | size of `c` | index `i` along `c` |
| `["c", "t"]` | size of `c` × size of `t` | one combination of indices (see below) |

When `referenced_axes` lists more than one axis, the elements are defined for every combination of indices, iterating over the last axis first (as in nested loops, with the first axis as the outer loop).

For example, with `referenced_axes: ["c", "t"]`, 2 channels and 3 timepoints:

| Element `i` | `c` index | `t` index |
| - | - | - |
| 0 | 0 | 0 |
| 1 | 0 | 1 |
| 2 | 0 | 2 |
| 3 | 1 | 0 |
| 4 | 1 | 1 |
| 5 | 1 | 2 |


### Referencing elements and axis elements

Traits and extensions reference the objects declared in an Axis Elements object using the [`Locator` interface of RFC-8](rfcs:rfc8:locator-interface).
The field that holds the locator defines which object types it accepts.
This RFC defines the following object types:

| Object type | Declared by |
| - | - |
| `channel` | an Element object of type `channel` |
| `element` | an Element object of type `element` |
| `axis_elements` | an Axis Elements object |

Fields defined by this RFC always hold a full locator object, as RFC-8 requires. An object in the same document is located with a single `id` step, e.g. `{"steps": [{"type": "id", "id": "<id>"}]}`.

> [!NOTE]
> RFC-8 lists a plain ID string shorthand for locators as an open question. If RFC-8 adopts it, the locator fields of this RFC accept it too.

#### Single elements

A field that refers to one channel holds a locator to an object of type `channel`:

> [!NOTE]
> For a normative application, see the [biochemical metadata](#biochemical-metadata) trait below.


```jsonc
"coordinate_system": {
  "type": "coordinate_system",
  "id": "c0a9f3b1",
  "name": "intrinsic",
  "axes": [
    {"name": "c", "type": "channel"},
    {"name": "y", "type": "space"},
    {"name": "x", "type": "space"}
  ],
//...
"axis_elements": [
  {
    "type": "axis_elements",
    "id": "b167dcde",
    "referenced_axes": ["c"],
    "elements": [
      {"type": "channel", "id": "e5ffac50", "name": "DAPI"},
      {"type": "channel", "id": "01bd1e89", "name": "Lamin B1"}
    ]
  }
]
},
//...
{
  "type": "biochemical_metadata",
  "channel_info": [
    {"channel_ref": {"steps": [{"type": "id", "id": "01bd1e89"}]}, "entities": [{"name": "Lamin B1", "role": "target", "external_ids": ["uniprot:P20700"]}]},
    {"channel_ref": {"steps": [{"type": "id", "id": "e5ffac50"}]}, "entities": [{"name": "nuclei", "role": "observed-entity", "external_ids": ["GO:0005634"]}]}
  ]
}
```

#### Whole coordinate sets

A trait that holds one value per element MAY reference an Axis Elements object (with a locator to an object of type `axis_elements`) instead of referencing each element.
The values are then aligned with the elements of that Axis Elements object, and can be stored either inline or in a Zarr array.
RFC-8 recommends naming locator fields `ref`. Such a trait names the field `axis_elements` instead, under RFC-8's exception for clearer names: the trait can hold other locators too (e.g. to Zarr arrays of values), and the name says what the field locates.

Inline values are listed in element order: the `i`-th value belongs to the `i`-th element.
The number of values MUST equal the product of the sizes of the axes in `referenced_axes` (1 when empty).

> [!NOTE]
> The normalization statistics examples below are non-normative and
> "https://example.org/stats/normalization" is a mock-up.
> They are presented only to demonstrate the referencing mechanism.
> The `extension_manifest` that RFC-8 requires for a custom trait type is omitted for brevity.

```jsonc
"coordinate_system": {
  "type": "coordinate_system",
  "id": "9d2e6a70",
  "name": "intrinsic",
  "axes": [
    {"name": "t", "type": "time"},
    {"name": "c", "type": "channel"},
    {"name": "y", "type": "space"},
    {"name": "x", "type": "space"}
  ],
//...
"axis_elements": [
  {
    "type": "axis_elements",
    "id": "7a1c4e02",
    "referenced_axes": ["c", "t"]
  }
]
},
// Considering a 2-channel, 3-timepoint image, the following inline values are aligned with the elements of `7a1c4e02` in element order:
{
  "type": "https://example.org/stats/normalization",
  "axis_elements_ref": {"steps": [{"type": "id", "id": "7a1c4e02"}]},
  "values": {"mean": [412.0, 422.0, 442.0, 360.5, 380.5,  320.5], "std": [88.1,  86.1, 83.1,75.3, 72.3,  65.4]}
}
```

When the amount of values is too large for an inlined JSON array, values can be provided in Zarr arrays.
Zarr arrays are referenced with an RFC-8 locator that locates a Zarr array.

The array's shape MUST equal the sizes of the axes in `referenced_axes`, in the same order.
The value for a combination of indices is then read directly at those indices, which is equivalent to the element order defined above.
When `referenced_axes` is empty, the array MUST have shape `[1]`.

```json
{
  "type": "https://example.org/stats/normalization",
  "axis_elements_ref": {"steps": [{"type": "id", "id": "7a1c4e02"}]},
  "values": {
    "mean": {"steps": [{"type": "zarr", "path": "./stats/mean"}]},
    "std":  {"steps": [{"type": "zarr", "path": "./stats/std"}]}
  }
}
```
#### Resolution

Locators are resolved as defined in [RFC-8](rfcs:rfc8:locator-interface-resolution).
Implementations MUST report an error for an unresolvable locator. The error SHOULD invalidate only the entry or field that holds it.

#### Subsetting and reordering

Tools that subset or reorder an axis MUST keep the IDs of retained elements.

### Color images

Some images store color as separate planes along a channel axis, e.g. an RGB brightfield image with three channels.
The `color_image` trait states that a set of channels together forms one color image, and optionally names its color space.
Readers can then show the image in true color instead of guessing from, e.g., three `uint8` channels.

User stories:

- [STORY-122](https://german-bioimaging.github.io/ome-zarr-stories/stories/STORY-122): RGB images as one color image
- [STORY-123](https://german-bioimaging.github.io/ome-zarr-stories/stories/STORY-123): Color space of RGB data (partly covered: `"srgb"`, `"srgb-linear"` and `"unknown"` are supported; other color spaces and embedded ICC profiles are deferred)

| Property | Value |
| - | - |
| Trait type | `color_image` (built-in) |
| Tier | Recommended |
| Carried by | The node whose coordinate system declares the channels |

#### Trait object

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | Value MUST be `"color_image"`. |
| `"images"` | array of Color Image objects | yes | One entry per color image of the node. MUST NOT be empty. |

#### Color Image object

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"model"` | string | yes | Value MUST be `"multi-channel-RGB"`. |
| `"components"` | object | yes | If "model" is "multi-channel-RGB", it maps the fields `"R"`, `"G"` and `"B"` each to a locator to an object of type `channel`, corresponding to the red, green and blue components of the color image.|
| `"color_space"` | string | no | One of `"srgb"`, `"srgb-linear"` or `"unknown"`, with the meanings of the [CSS Color Level 4](https://www.w3.org/TR/css-color-4/#predefined) predefined color spaces of the same name. When absent, the color space is unknown. |


> [!NOTE]
> The scenario of a single-channel RGB image is theoretically desirable
> However, we do not know of current Zarr implementations that support struct dtypes, which would be needed in this scenario.
> The spec update may be done in a follow-up RFC without breaking changes.
> For example, it could relax the MUST in `"model"` to accept a value `"single-channel-RGB"` and mapping `"components"` to a single locator to an object of type `channel`.

#### Rules

- Components are display values. Readers SHOULD display them with one shared window covering the full range of the data type, unless separate rendering metadata specifies otherwise.
- A node MUST NOT carry more than one `color_image` trait, as RFC-8 forbids two traits of the same type in one `traits` array. A node with several color images lists them all in `images`.
- Readers that do not support this trait MAY display the referenced channels individually. The pixel values keep their meaning either way.
- Readers SHOULD treat an unrecognized `color_space` value as `"unknown"`.

:::{dropdown} Example

```json
{
  "type": "color_image",
  "images": [
    {
      "model": "multi-channel-RGB",
      "components": {
        "R": {"steps": [{"type": "id", "id": "a1f03c27"}]},
        "G": {"steps": [{"type": "id", "id": "5e9b21d4"}]},
        "B": {"steps": [{"type": "id", "id": "c07d8e19"}]}
      },
      "color_space": "srgb"
    }
  ]
}
```
:::

#### Future extensions

Future versions can add values to `model` (e.g. `"multi-channel-RGBA"`), further `color_space` values (e.g. `"display-p3"`, `"a98-rgb"`), and fields for device-specific color profiles (e.g. ICC profiles).
Adding values or optional fields is a compatible change.

### Biochemical metadata

#### Overview

Channels are usually described in terms of what they show: a nucleus stained with DAPI, a protein tagged with GFP, collagen seen through its birefringence.
This information is essential for reusing and searching image data, but OME-Zarr has so far had no place for it.
Projects have filled the gap with their own schemas, such as the Dynamic Cell Atlas (DCA) channel metadata and the Optical Pooled Screens (OPS) data standard.

The `biochemical_metadata` trait provides a common structure for this information.
For each channel, it records the entities involved in producing the signal and what they show, how they relate to each other, how the specimen produces the signal, and how the signal is associated with the specimen.

Despite its name, the trait applies to any specimen: biological, chemical or material.

| Property | Value |
| - | - |
| Trait type | `biochemical_metadata` (built-in) |
| Tier | Optional |
| Carried by | The node whose coordinate system declares the channels |

When present, the trait MUST be carried by a node that declares channels, and MUST reference them as described in [Referencing elements and axis elements](#referencing-elements-and-axis-elements).
Readers that don't support the trait MAY ignore it; the pixel data keeps its meaning either way.

#### Trait object

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"type"` | string | yes | MUST be `"biochemical_metadata"`. |
| `"channel_info"` | array of Channel Biochemical Info entries | yes | One entry per described channel. Each entry references exactly one channel. Entries MAY appear in any order and need not cover every channel. Channels that share metadata (e.g. the components of a color image) each get their own entry. A channel MUST NOT appear in more than one entry. |

#### Channel Biochemical Info entry

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"channel_ref"` | locator | yes | Locator to an object of type `channel`. |
| `"entities"` | array of Entity objects | no | The entities involved in producing and interpreting the signal. |
| `"relationships"` | array of Relationship objects | no | Relations between entities of this entry. |
| `"signal_type"` | string | no | How the specimen produces the signal. See [Signal types](#signal-types). |
| `"labeling"` | array of string | no | How the signal is associated with the specimen. See [Labeling](#labeling). |
| `"description"` | string | no | Free text describing the channel. Readers SHOULD NOT parse it. |

When a channel is one component of a color image, its entry describes the color image the channel belongs to, not the component alone (e.g. hematoxylin and eosin for each channel of an H&E RGB image).

#### Entity object

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"name"` | string | yes | Human-readable name. MUST be unique within the entry. Used to refer to the entity in relationships. |
| `"role"` | string | no | The entity's role in the channel. See [Roles](#roles). When absent, the role is unspecified. |
| `"external_ids"` | array of string | no | Identifiers of the entity in databases or ontologies, as CURIEs (`prefix:identifier`) or URIs. CURIE prefixes SHOULD be [Bioregistry](https://bioregistry.io) preferred prefixes. |

An entry MAY contain any combination of roles.
Entities without a role, such as primary antibodies, MAY be linked to other entities through relationships.

#### Relationship object

| Field | Type | Required? | Notes |
| - | - | - | - |
| `"subject"` | string | yes | Name of an entity in the same entry. |
| `"relation"` | string | yes | See [Relations](#relations). |
| `"object"` | string | yes | Name of an entity in the same entry. |

Entities are referenced by name rather than ID because relationships are scoped to a single entry; this keeps the trait simple.

#### Vocabulary

The values below are deliberately coarse.
They give a shared structure for describing channels across communities and techniques, not a formal model of the underlying chemistry or biology.
Writers SHOULD pick the closest fit, and readers SHOULD NOT infer more than the definitions state.

Multi-word values are written in `kebab-case`, following the vocabulary rule of [RFC-15](rfcs:rfc15).

##### Roles

| Role | Definition | Examples |
| - | - | - |
| `signal` | The entity that produces the detected signal. | DAPI, Alexa Fluor 555, GFP |
| `target` | The entity to which the signal-producing entity is bound or attached. | DNA, Lamin B1 |
| `observed-entity` | The structure, substance or process that the channel is used to observe. | nucleus, nuclear lamina, kinase activity |

##### Relations

> [!NOTE]
> Relations are optional, deliberately coarse and often encyclopedic ("DAPI binds DNA").
> We don't expect them to be used heavily, but kept it in the spec as it allows for a more complete
> structured description of the channel when needed.
> The kinds of relations may be extended in future RFCs, but the current set is expected to generically cover a wide range of use cases.

| Relation | Definition | Example |
| - | - | - |
| `binds` | The subject physically binds the object. | DAPI binds DNA |
| `labels` | The subject is attached to, or marks, the object by any mechanism. | Alexa Fluor 555 labels anti-Lamin B1 |
| `fused-to` | The subject is genetically fused to the object. | mEGFP fused-to H2B |
| `located-in` | The subject is located in the object. | Lamin B1 located-in nuclear lamina |
| `reports-on` | The subject's signal reflects the state of the object. | GCaMP reports-on calcium concentration |

##### Signal types

> [!NOTE]
>  While this information may be also captured in traits/extensions for acquisition parameters, it is useful to have a coarse description of the signal type in the biochemical metadata trait for searching and filtering.
> In particular, it is useful when converting data that uses community extensions such as the Dynamic Cell Atlas and Optical Pooled Screens specifications.

| Signal type | Definition |
| - | - |
| `fluorescence` | The specimen emits optical light after excitation. |
| `luminescence` | The specimen emits optical light without excitation, e.g. through a chemical reaction. |
| `light-modulation` | The specimen alters incident optical light, e.g. by absorption, phase shift, scattering or birefringence. |
| `x-ray` | The specimen emits or alters X-rays. |
| `electron` | The specimen emits or alters electrons. |
| `ion` | The specimen releases ions. |

Optical light refers to the ultraviolet, visible and infrared range.

`signal_type` complements the `signal` role: the role identifies the entities that produce signal, and `signal_type` states how.
The distinction matters because the same entity can yield different signals; eosin, for example, can be imaged through its absorption or through its fluorescence.

##### Labeling

| Labeling | Definition |
| - | - |
| `intrinsic` | The signal arises from the native properties of the specimen. |
| `extrinsic` | The signal arises from something introduced into or applied to the specimen; the mechanism is not specified. |
| `genetically-encoded` | The signal arises from a genetically encoded molecule, such as a fluorescent protein, a sensor or a luciferase. |
| `dye` | The signal arises from an applied chemical dye or stain. |
| `antibody` | The signal is associated with its target through antibody binding. |
| `affinity-reagent` | The signal is associated with its target through a non-antibody binder, such as phalloidin or a lectin. |
| `hybridization-probe` | The signal is associated with its target through a nucleic-acid probe, as in FISH. |
| `metabolic` | The signal arises from a label incorporated by the specimen's metabolism, such as EdU or a stable isotope. |
| `predicted` | The signal is produced by a computational model, as in virtual staining. |

`labeling` is an array because a channel can combine several mechanisms.
For example, with a self-labeling tag such as HaloTag, the cell expresses a tag protein that then binds an applied fluorescent dye; such a channel has `"labeling": ["genetically-encoded", "dye"]`.

##### Extending the vocabulary

The values of `role`, `relation`, `signal_type` and `labeling` are extension points:

- Future RFCs MAY add built-in values. Adding a value is a compatible change.
- Extensions MAY define custom values as URIs, formed from the extension ID and a local name, as RFC-8 does for custom types.
- Readers MUST NOT reject a trait because of an unknown value. They MAY treat the affected field, entity or relationship as unspecified.

#### Validation rules

- Entity names MUST be unique within an entry.
- `subject` and `object` MUST be names of entities in the same entry.
- Values of `role`, `relation`, `signal_type` and `labeling` MUST be either a value defined in this section or a URI.

#### Examples

:::{dropdown} Nuclear stain

```json
{
  "type": "biochemical_metadata",
  "channel_info": [
    {
      "channel_ref": {"steps": [{"type": "id", "id": "e5ffac50"}]},
      "signal_type": "fluorescence",
      "labeling": ["dye"],
      "entities": [
        {"name": "DAPI", "role": "signal", "external_ids": ["CHEBI:51231"]},
        {"name": "DNA", "role": "target", "external_ids": ["CHEBI:16991"]},
        {"name": "nucleus", "role": "observed-entity", "external_ids": ["GO:0005634"]}
      ],
      "relationships": [
        {"subject": "DAPI", "relation": "binds", "object": "DNA"},
        {"subject": "DNA", "relation": "located-in", "object": "nucleus"}
      ]
    }
  ]
}
```
:::

:::{dropdown} Genetically encoded tag

```json
{
  "channel_ref": {"steps": [{"type": "id", "id": "01bd1e89"}]},
  "signal_type": "fluorescence",
  "labeling": ["genetically-encoded"],
  "entities": [
    {"name": "mEGFP", "role": "signal"},
    {"name": "H2B", "role": "target"},
    {"name": "chromatin", "role": "observed-entity", "external_ids": ["GO:0000785"]}
  ],
  "relationships": [
    {"subject": "mEGFP", "relation": "fused-to", "object": "H2B"}
  ]
}
```
:::

:::{dropdown} Lectin marker for the nuclear envelope

```json
{
  "channel_ref": {"steps": [{"type": "id", "id": "a3c71e09"}]},
  "signal_type": "fluorescence",
  "labeling": ["affinity-reagent"],
  "entities": [
    {"name": "Concanavalin A, 488 conjugate", "role": "signal"},
    {"name": "N-linked glycans", "role": "target"},
    {"name": "nuclear envelope", "role": "observed-entity", "external_ids": ["GO:0005635"]}
  ],
  "relationships": [
    {"subject": "Concanavalin A, 488 conjugate", "relation": "binds", "object": "N-linked glycans"}
  ]
}
```
:::

:::{dropdown} Non-biological specimen: microplastics stained with Nile Red

```json
{
  "channel_ref": {"steps": [{"type": "id", "id": "4c2e9b71"}]},
  "signal_type": "fluorescence",
  "labeling": ["dye"],
  "entities": [
    {"name": "Nile Red", "role": "signal", "external_ids": ["CHEBI:52169"]},
    {"name": "polystyrene", "role": "target", "external_ids": ["CHEBI:53276"]}
  ],
  "relationships": [
    {"subject": "Nile Red", "relation": "binds", "object": "polystyrene"}
  ]
}
```
:::

##### Complex scenarios

These examples describe channels of real datasets in the [BioImage Archive](https://www.ebi.ac.uk/bioimage-archive/).
The channel IDs are illustrative, as the archived files are not OME-Zarr.

::::{dropdown} FRET: MgATP²⁻ biosensor

[S-BIAD229](https://www.ebi.ac.uk/biostudies/bioimages/studies/S-BIAD229) contains images of *Arabidopsis* plants expressing the ATP sensor AT1.03, here imaged in leaf guard cells ([example image](https://beta.bioimagearchive.org/bioimage-archive/image/0746758c-a4b5-450a-be37-108cc24227cf), [OME-Zarr](https://livingobjects.ebi.ac.uk/bioimaging-integrator-data/S-BIAD229/0746758c-a4b5-450a-be37-108cc24227cf/4d721739-c487-48b0-a2cb-3b26e50ba50d.ome.zarr/0), [paper](https://doi.org/10.1038/s41467-022-28263-2)).
The sensor is expressed from the constitutive 35S promoter and directed to the chloroplast stroma by a transketolase transit peptide (TKTP).
The stroma is therefore the target in all three sensor channels.
Guard cells are listed without a role, as they are the imaged cell type and not something the sensor selects for.

AT1.03 is a single protein: the ε subunit of a bacterial ATP synthase links a donor (mseCFP) to an acceptor (cp173Venus).
MgATP²⁻ binding brings the two closer and increases energy transfer, so donor emission falls and sensitized acceptor emission rises.
The ratio of the two emissions reports on MgATP²⁻, so both `Ch1-T2` and `ChS2-T2` list it as the observed entity.
Directly excited acceptor (`ChS2-T1`) does not depend on energy transfer, so it lists no observed entity.

In the FRET channel (`ChS2-T2`) the donor has no role, as the signal of interest is the sensitized emission of the acceptor.
Channel names are the original microscope labels.

:::{note}
The built-in relations do not cover energy transfer, so the example uses a custom relation.
`https://example.org/fret#transfers-energy-to` is a mock-up, see [extension mechanism](#extending-the-vocabulary).
:::

```jsonc
{
//...
    "axis_elements": [
      {
        "type": "axis_elements",
        "id": "b167dcde",
        "referenced_axes": ["c"],
        "elements": [
          {"type": "channel", "id": "36e7d0ab", "name": "ChS2-T1"},
          {"type": "channel", "id": "d1a40c7e", "name": "Ch1-T2"},
          {"type": "channel", "id": "8b52f9e3", "name": "ChS2-T2"},
          {"type": "channel", "id": "5c09be14", "name": "Ch2-T2"},
          {"type": "channel", "id": "e2f7716d", "name": "T PMT-T2"}
        ]
      }
    ]
//...
},
//...
{
  "type": "biochemical_metadata",
  "channel_info": [
    {
      "channel_ref": {"steps": [{"type": "id", "id": "36e7d0ab"}]},
      "signal_type": "fluorescence",
      "labeling": ["genetically-encoded"],
      "description": "Acceptor: excitation 515 nm, emission 526-545 nm",
      "entities": [
        {"name": "cp173Venus", "role": "signal"}
        {"name": "chloroplast stroma", "role": "target", "external_ids": ["GO:0009570"]},
        {"name": "ATP synthase epsilon subunit"},
        {"name": "mseCFP"}      ],
      "relationships": [
        {"subject": "mseCFP", "relation": "fused-to", "object": "ATP synthase epsilon subunit"},
        {"subject": "cp173Venus", "relation": "fused-to", "object": "ATP synthase epsilon subunit"}
      ]
    },
    {
      "channel_ref": {"steps": [{"type": "id", "id": "d1a40c7e"}]},
      "signal_type": "fluorescence",
      "labeling": ["genetically-encoded"],
      "description": "Donor: excitation 458 nm, emission 470-507 nm; decreases with MgATP2-",
      "entities": [
        {"name": "mseCFP", "role": "signal"},
        {"name": "chloroplast stroma", "role": "target", "external_ids": ["GO:0009570"]},
        {"name": "MgATP2-", "role": "observed-entity", "external_ids": ["CHEBI:30617"]},
        {"name": "ATP synthase epsilon subunit"},
        {"name": "cp173Venus"}
      ],
      "relationships": [
        {"subject": "mseCFP", "relation": "fused-to", "object": "ATP synthase epsilon subunit"},
        {"subject": "cp173Venus", "relation": "fused-to", "object": "ATP synthase epsilon subunit"},
        {"subject": "mseCFP", "relation": "https://example.org/fret#transfers-energy-to", "object": "cp173Venus"},
        {"subject": "mseCFP", "relation": "reports-on", "object": "MgATP2-"}
      ]
    },
    {
      "channel_ref": {"steps": [{"type": "id", "id": "8b52f9e3"}]},
      "signal_type": "fluorescence",
      "labeling": ["genetically-encoded"],
      "description": "FRET: donor excitation 458 nm, acceptor emission 526-545 nm; increases with MgATP2-",
      "entities": [
        {"name": "cp173Venus", "role": "signal"},
        {"name": "chloroplast stroma", "role": "target", "external_ids": ["GO:0009570"]},
        {"name": "MgATP2-", "role": "observed-entity", "external_ids": ["CHEBI:30617"]},
        {"name": "ATP synthase epsilon subunit"},
        {"name": "mseCFP"}
     ],
      "relationships": [
        {"subject": "mseCFP", "relation": "fused-to", "object": "ATP synthase epsilon subunit"},
        {"subject": "cp173Venus", "relation": "fused-to", "object": "ATP synthase epsilon subunit"},
        {"subject": "mseCFP", "relation": "https://example.org/fret#transfers-energy-to", "object": "cp173Venus"},
        {"subject": "cp173Venus", "relation": "reports-on", "object": "MgATP2-"}
      ]
    },
    {
      "channel_ref": {"steps": [{"type": "id", "id": "5c09be14"}]},
      "signal_type": "fluorescence",
      "description": "Chlorophyll autofluorescence: excitation 458 nm, emission 629-700 nm",
      "entities": [
        {"name": "chlorophyll", "role": "signal", "external_ids": ["CHEBI:28966"]}
      ]
    },
    {
      "channel_ref": {"steps": [{"type": "id", "id": "e2f7716d"}]},
      "signal_type": "light-modulation",
      "description": "Transmitted light"
    }
  ]
}
```
::::

:::{dropdown} FRET: interaction between two tagged proteins

[S-BIAD2406](https://www.ebi.ac.uk/biostudies/bioimages/studies/S-BIAD2406) contains FRET images of A549 cells co-expressing CFP-EGFR and YFP-GRB2.
Each field has a donor (`DD`), a FRET (`DA`) and an acceptor (`AA`) image, shown here as three channels of one image.
The FRET channel lists both fusion proteins. The donor and its partner have no role, as the detected signal comes from the acceptor.

> [!NOTE]
> The built-in relations do not cover energy transfer, so the example uses a custom relation.
> "https://example.org/fret#transfers-energy-to" is a mock-up, see [extension mechanism](#extending-the-vocabulary).

```jsonc
{
//...
    "axis_elements": [
      {
        "type": "axis_elements",
        "id": "b167dcde",
        "referenced_axes": ["c"],
        "elements": [
          {"type": "channel", "id": "d1a40c7e", "name": "DD"},
          {"type": "channel", "id": "8b52f9e3", "name": "DA"},
          {"type": "channel", "id": "36e7d0ab", "name": "AA"}
        ]
      }
    ]
//...
},
//...
{
  "type": "biochemical_metadata",
  "channel_info": [
    {
      "channel_ref": {"steps": [{"type": "id", "id": "d1a40c7e"}]},
      "signal_type": "fluorescence",
      "labeling": ["genetically-encoded"],
      "description": "DD: donor excitation, donor emission",
      "entities": [
        {"name": "CFP", "role": "signal"},
        {"name": "EGFR", "role": "target", "external_ids": ["uniprot:P00533"]}
      ],
      "relationships": [
        {"subject": "CFP", "relation": "fused-to", "object": "EGFR"}
      ]
    },
    {
      "channel_ref": {"steps": [{"type": "id", "id": "8b52f9e3"}]},
      "signal_type": "fluorescence",
      "labeling": ["genetically-encoded"],
      "description": "DA: donor excitation, acceptor emission; not corrected for spectral bleed-through",
      "entities": [
        {"name": "YFP", "role": "signal"},
        {"name": "GRB2", "role": "target", "external_ids": ["uniprot:P62993"]},
        {"name": "CFP"},
        {"name": "EGFR", "external_ids": ["uniprot:P00533"]},
        {"name": "EGFR-GRB2 complex", "role": "observed-entity", "external_ids": ["GO:0070436"]}
      ],
      "relationships": [
        {"subject": "CFP", "relation": "fused-to", "object": "EGFR"},
        {"subject": "YFP", "relation": "fused-to", "object": "GRB2"},
        {"subject": "CFP", "relation": "https://example.org/fret#transfers-energy-to", "object": "YFP"},
        {"subject": "YFP", "relation": "reports-on", "object": "EGFR-GRB2 complex"}
      ]
    },
    {
      "channel_ref": {"steps": [{"type": "id", "id": "36e7d0ab"}]},
      "signal_type": "fluorescence",
      "labeling": ["genetically-encoded"],
      "description": "AA: acceptor excitation, acceptor emission",
      "entities": [
        {"name": "YFP", "role": "signal"},
        {"name": "GRB2", "role": "target", "external_ids": ["uniprot:P62993"]}
      ],
      "relationships": [
        {"subject": "YFP", "relation": "fused-to", "object": "GRB2"}
      ]
    }
  ]
}
```
:::

:::{dropdown} Self-labeling tag: HaloTag with an applied dye
[S-BIAD8](https://www.ebi.ac.uk/biostudies/bioimages/studies/S-BIAD8) includes single-molecule localization microscopy (SMLM) data of U2OS cells with the nucleoporin Nup96 endogenously tagged with, among others, HaloTag or SNAP-tag.
HaloTag was labeled with several dyes; this example describes the Cy5 data (`U2OS-Nup96-Halo-Cy5`).


```json
{
  "channel_ref": {"steps": [{"type": "id", "id": "f20b6d94"}]},
  "signal_type": "fluorescence",
  "labeling": ["genetically-encoded", "dye"],
  "entities": [
    {"name": "Cy5", "role": "signal", "external_ids": ["CHEBI:37989"]},
    {"name": "HaloTag"},
    {"name": "Nup96", "role": "target", "external_ids": ["uniprot.chain:PRO_0000019930"]},
    {"name": "nuclear pore", "role": "observed-entity", "external_ids": ["GO:0005643"]}
  ],
  "relationships": [
    {"subject": "Cy5", "relation": "labels", "object": "HaloTag"},
    {"subject": "HaloTag", "relation": "fused-to", "object": "Nup96"},
    {"subject": "Nup96", "relation": "located-in", "object": "nuclear pore"}
  ]
}
```
:::


:::{dropdown} Cell-specific genetically encoded ion sensor

[S-BIAD1314](https://www.ebi.ac.uk/biostudies/bioimages/studies/S-BIAD1314) contains calcium imaging of *Drosophila* larvae, including recordings of the calcium sensor GCaMP6s expressed in SeIN128, a descending GABAergic neuron.
This example describes the GCaMP6s channel of those recordings (files named `72F11_Chrimson_4185_Gcamp_*`).
The cell type is an entity without a role, linked to the sensor with `located-in`.

```json
{
  "channel_ref": {"steps": [{"type": "id", "id": "5c98e1f7"}]},
  "signal_type": "fluorescence",
  "labeling": ["genetically-encoded"],
  "description": "GCaMP6s in SeIN128 axons, expressed with the split-Gal4 driver SS04185 (R54B01-Gal4.AD; R46E07-Gal4.DBD > 20xUAS-IVS-GCaMP6s). Recorded while Basin neurons are activated optogenetically. Fluorescence increases with intracellular calcium.",
  "entities": [
    {"name": "GCaMP6s", "role": "signal"},
    {"name": "calcium ion", "role": "observed-entity", "external_ids": ["CHEBI:29108"]},
    {"name": "SeIN128 neuron", "external_ids": ["FBbt:00053289"]}}
  ],
  "relationships": [
    {"subject": "GCaMP6s", "relation": "reports-on", "object": "calcium ion"},
    {"subject": "GCaMP6s", "relation": "located-in", "object": "SeIN128 neuron"}
  ]
}
```
#### Conversion from existing schemas (non-normative)

`signal_type`, `labeling` and `description` allow channel metadata from DCA v0.2 and OPS 0.1.0 to be converted without loss, except as noted below.

| DCA / OPS | `biochemical_metadata` |
| - | - |
| `channel_type: fluorescence` | `signal_type: fluorescence` |
| `channel_type: chromogenic` | `signal_type: light-modulation`; `labeling` from `marker_type` if present, otherwise `["extrinsic"]` |
| `channel_type: labelfree` | `signal_type: light-modulation`, `labeling: ["intrinsic"]` |
| `channel_type: predicted` | `labeling: ["predicted"]` |
| `marker_type: endogenous_tag` | `labeling: ["genetically-encoded"]` |
| `marker_type: live_cell_dye`, `fixed_dye` | `labeling: ["dye"]` |
| `marker_type: antibody` | `labeling: ["antibody"]` |
| `description` | `description` |
| `biological_target` | entity with role `observed-entity` |
| `marker`, `fluorophore` | entity with role `signal`, or `target` for a tagged protein |

In the reverse direction, `light-modulation` with `intrinsic` maps to `labelfree`, and `light-modulation` with any other labeling maps to `chromogenic`.

The distinction between `live_cell_dye` and `fixed_dye` is not preserved, as it describes the state of the specimen rather than the channel.

#### Scope

Instrument settings, such as excitation and emission wavelengths or detector configuration, are out of scope for this trait.
So are channels that don't depict the specimen, such as dark frames or illumination references.
