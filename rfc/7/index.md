~    ---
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
    manual_status: D3
    status_note: authors open PR
    description: Channel-level metadata
    date: "2026-12-11"
    ---

    # RFC-7: Channel-Level Metadata

    (rfcs:rfc7)=

    Identify individual channels (and elements of other axes) and attach metadata to them.

    ## Status

    This RFC is a draft.
    Authors are opening a PR (`D3`).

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
    Furthermore, other types of axes can benefit from a standard way to attach metadata to individual indices or index ranges.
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
    : The axes that a Coordinates object describes, listed in `referenced_axes`.

    Element
    : One index along the referenced axes, or one combination of indices when several axes are listed, such as one channel or one channel×timepoint pair. All indices count along the highest-resolution array.

    Interval
    : A named, contiguous range of indices along one axis, from `start` (inclusive) to `stop` (exclusive), such as a developmental stage in a time-lapse.

    Coordinates object
    : An entry in the `coordinates` array of a multiscale's intrinsic coordinate system. It declares IDs for elements or intervals, inspired by xarray's coordinates.

    Trait
    : A metadata object that attaches meaning to elements, intervals or whole Coordinates objects by referencing their IDs, such as `biochemical_metadata` or `color_image`. See [RFC-8](rfcs:rfc8:abstract-structure-traits).

    Reference
    : A pointer to an object by its ID, following [RFC-8](rfcs:rfc8:reference-interface), optionally in another document. A plain ID string is enough when a field accepts only one reference type.

    ### Proposal (short form)

    The [Extended proposal](#extended-proposal) gives the full definitions, and worked examples of how the channel referencing mechanism extends to other kinds of axes.

    This RFC adds four main things: a way to give every channel an ID, a way to reference channels (and other elements) by that ID, a way to attach biochemical meaning to a channel through that ID, and a way to group three channels into one RGB color image.


    #### 1. Identifying channels

    The intrinsic coordinate system of a multiscale MAY have a `coordinates` array.
    Each entry gives IDs to the elements of one or more axes, here the channels:

    ```json
    "coordinates": [
    {
        "type": "coordinates",
        "id": "b167dcde",
        "referenced_axes": ["c"],
        "elements": [
        {"type": "channel", "id": "e5ffac50", "name": "DAPI"},
        {"type": "channel", "id": "01bd1e89", "name": "Lamin B1"}
        ]
    }
    ]
    ```

    - IDs follow the [RFC-8 ID rules](rfcs:rfc8:ids), MUST be unique within the document and MAY be UUIDs.
    - An empty `referenced_axes: []` refers to an implicit unary axis, such as the single channel of an image without a `c` axis.
    - A `referenced_axes` list with several axes refers to combinations of indices, such as a channel×timepoint pair.
    - Elements carry only `type`, `id` and `name`. All other metadata lives in traits that reference elements by ID.
    - Tools that subset or reorder an axis MUST keep the IDs of the elements they keep.
    - `coordinates` MUST NOT appear in other coordinate systems. Those refer to elements through RFC-8 references.

    #### 2. Referencing elements

    Traits and extensions can refer to elements, intervals or to the set of referenced axes as a whole.

    For example, a trait may attach metadata to a channel by referencing its ID. An extension may attach normalization statistics to every channel×timepoint pair at once by referencing the ID of a Coordinates object with `referenced_axes: ["c", "t"]` and a Zarr array of matching shape.

    Examples are provided in the [Extended proposal](#extended-proposal).

    See [Resolution](#resolution) for how unresolvable references are handled.

    #### 3. Biochemical metadata

    The built-in `biochemical_metadata` trait says what each channel shows.
    Each entry in `channel_info` lists `entities`.
    Every entity has a `name`, and can have an optional `role` and `external_ids` (which SHOULD be CURIEs using [Bioregistry](https://bioregistry.io) preferred prefixes).

    The current roles are:

    - `signal`: what produces the signal (DAPI, GFP)
    - `target`: what the signal is attached to or binds (DNA, Lamin B1)
    - `observed-entity`: what the channel is used to observe (nucleus)

    ```json
    {
    "type": "biochemical_metadata",
    "channel_info": [
        {
        "channel": "e5ffac50",
        "entities": [
            {"name": "DAPI", "role": "signal", "external_ids": ["CHEBI:51231"]},
            {"name": "nucleus", "role": "observed-entity", "external_ids": ["GO:0005634"]}
        ]
        },
        {
        "channel": "01bd1e89",
        "entities": [
            {"name": "anti-Lamin B1, Alexa Fluor 555", "role": "signal"},
            {"name": "Lamin B1", "role": "target", "external_ids": ["uniprot:P20700"]},
            {"name": "nuclear lamina", "role": "observed-entity", "external_ids": ["GO:0005652"]}
        ]
        }
    ]
    }
    ```

    - Each entry references exactly one channel.
    - Entries MAY appear in any order and need not cover every channel.
    - Channels that share metadata (e.g. the components of a color image) each get their own entry.
    - A channel MUST NOT appear in more than one entry.
    - Entity names MUST be unique within an entry.
    - The trait is in the Optional tier. Readers that don't support it still interpret the pixel data correctly.

    #### 4. Color images

    The built-in `color_image` trait states that three channels together form one RGB image, so that readers can show it in true color.
    It maps `R`, `G` and `B` to channel IDs, and can name the color space:

    ```json
    {
    "type": "color_image",
    "model": "RGB",
    "components": {"R": "a1f03c27", "G": "5e9b21d4", "B": "c07d8e19"},
    "color_space": "srgb"
    }
    ```

    - The three channels MUST be distinct, and need not be adjacent on the `c` axis.
    - The trait is in the Recommended tier. Readers that don't support it MAY display the channels individually.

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
    - MUST be extensible to complex scenarios (e.g. FRET, SNAP/Halo tags, transiently expressed constructs, genetically encoded sensors).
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

    ## Prior art

    ### Xarray

    TBD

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

    ### The `coordinates` block

    Inspired by xarray's model, we propose a `coordinates` block in the `ome` metadata, inside the Coordinate System interface.

    Building upon RFC-8 version 2, the Coordinate System interface is extended with the field `coordinates`, which declares IDs and names for elements of axes (or combinations thereof) and for intervals. Other metadata is attached by traits that reference those IDs.
    For example, traits can then attach timestamps to the elements of an axis of type `time`, or normalization statistics to each combination of time and channel indices.

    #### Coordinate System interface

    The [RFC-8 Coordinate System interface](../8/index.md#coordinate-system-interface) gains one row (last):

    | Field | Type | Required? | Notes |
    | - | - | - | - |
    | `"type"` | string | yes | Value MUST be `"coordinate_system"`. |
    | `"id"` | string | yes | Value MUST be the identifier of the declared object. IDs MUST be unique within the JSON document where they are defined. IDs MUST follow the RFC-8 ID rules. |
    | `"name"` | string | no | More descriptive name for the coordinate system, if needed. |
    | `"axes"` | array of Axis objects | yes | Value MUST be an array of axes, as defined in RFC-5. |
    | `"coordinates"` | array of Coordinates objects | no | Value MUST be an array of Coordinates objects, as defined below. MUST NOT be present in coordinate systems other than the intrinsic coordinate system of a multiscale. |

    #### Coordinates object

    | Field | Type | Required? | Notes |
    | - | - | - | - |
    | `"type"` | string | yes | Value MUST be `"coordinates"`. |
    | `"id"` | string | yes | MUST follow the RFC-8 ID rules and be unique within the document. |
    | `"name"` | string | no | Non-empty, human-readable. |
    | `"referenced_axes"` | array of strings | see [Binding](#binding) | Each value MUST be the name of an axis in the enclosing coordinate system. Values MUST NOT repeat. An empty array refers to an implicit unary axis. |
    | `"elements"` | array of Element objects | see below | Laid out over the binding as defined below. |
    | `"intervals"` | array of Interval objects | see below | Ranges along a single axis. See [Intervals](#intervals). |

    A Coordinates object MAY contain `elements` or `intervals`, not both. Without either, its elements are implied by `referenced_axes`: they have no IDs and can only be addressed through the Coordinates object as a whole.

    Rules:

    - A `coordinates` field MUST only appear in the intrinsic coordinate system of a multiscale. Other coordinate systems (e.g. outputs of coordinate transformations, scenes) MUST NOT declare it. They refer to elements in the multiscale's coordinate system through references.
    - Axis sizes, and all indices, refer to the highest-resolution array of the multiscale (the first entry of the data array).
    - Coordinates objects MAY contain fields not defined here (e.g. future binding fields). Readers MUST ignore unknown fields, subject to the [Binding](#binding) rules.
    - Element and Interval objects MUST NOT contain fields other than those defined in this RFC.

    #### Element object

    An element is one index, or one combination of indices, along the axes listed in `referenced_axes`.

    | Field | Type | Required? | Notes |
    | - | - | - | - |
    | `"type"` | string | yes | The kind of element. This RFC defines `"channel"` (elements of an axis of type `channel`) and `"element"` (any other binding, including combinations of axes). |
    | `"id"` | string | yes | MUST follow the RFC-8 ID rules and be unique within the document. |
    | `"name"` | string | no | Non-empty, human-readable. |

    When `referenced_axes` is empty, `type` MAY be `"channel"` or `"element"`.
    It MUST NOT be `"channel"` if the image has an axis of type `channel`.

    Element objects MUST NOT contain fields other than those listed above.
    Metadata about elements MUST be expressed in traits that reference elements by `id`.

    #### Binding

    A Coordinates object MUST have exactly one binding field.
    This RFC defines one: `referenced_axes`.

    - Future RFCs MAY define other binding fields.
    - A reader that finds no binding field it supports MUST NOT interpret the elements, and SHOULD report the entry as unsupported.

    #### How elements map onto `referenced_axes`

    | `referenced_axes` | Number of elements (when listed) | Element `i` describes |
    | - | - | - |
    | `[]` | exactly 1 | the implicit unary axis, i.e. the whole image (e.g. the single channel of a `[y, x]` image) |
    | `["c"]` | size of `c` | index `i` along `c` |
    | `["c", "t"]` | size of `c` × size of `t` | one combination of indices (see below) |

    When `referenced_axes` lists more than one axis, elements are listed for every combination of indices, iterating over the last axis first (as in nested loops, with the first axis as the outer loop).

    For example, with `referenced_axes: ["c", "t"]`, 2 channels and 3 timepoints:

    | Element `i` | `c` index | `t` index |
    | - | - | - |
    | 0 | 0 | 0 |
    | 1 | 0 | 1 |
    | 2 | 0 | 2 |
    | 3 | 1 | 0 |
    | 4 | 1 | 1 |
    | 5 | 1 | 2 |

    #### Intervals

    A Coordinates object MAY declare `intervals` instead of `elements`: named, contiguous ranges along one axis, such as developmental stages in a time-lapse or a region of a z-stack.
    Traits can reference intervals just like elements.

    When a Coordinates object contains `intervals`, `referenced_axes` MUST name exactly one axis.

    ##### Interval object

    | Field | Type | Required? | Notes |
    | - | - | - | - |
    | `"type"` | string | yes | Value MUST be `"interval"`. |
    | `"id"` | string | yes | MUST follow the RFC-8 ID rules and be unique within the document. |
    | `"name"` | string | no | Non-empty, human-readable. |
    | `"start"` | integer | yes | First index of the interval (inclusive). |
    | `"stop"` | integer | yes | End of the interval (exclusive). MUST be greater than `start`. |

    Rules:

    - Indices refer to the axis of the highest-resolution array of the multiscale.
    - Intervals MAY overlap and MAY leave gaps.
    - Interval objects MUST NOT contain other fields. Metadata about intervals is expressed in traits that reference them by `id`.

    :::{dropdown} Example

    ```json
    {
    "type": "coordinates",
    "id": "bf0aa854",
    "referenced_axes": ["t"],
    "intervals": [
        {"type": "interval", "id": "19833df7", "name": "1-4 somites", "start": 0, "stop": 77},
        {"type": "interval", "id": "6d420f8d", "name": "5-9 somites", "start": 77, "stop": 212}
    ]
    }
    ```
    :::

    ### Referencing elements, intervals and coordinates

    Traits and extensions reference the objects declared in a Coordinates object using the [Reference interface of RFC-8](rfcs:rfc8:reference-interface).
    The `type` of a Reference MUST equal the `type` of the object it references:

    | Reference `type` | Refers to |
    | - | - |
    | `channel` | an Element object of type `channel` |
    | `element` | an Element object of type `element` |
    | `interval` | an Interval object |
    | `coordinates` | a Coordinates object |

    When a trait field accepts only one reference type, a plain ID string MAY be used as shorthand.
    Otherwise the full Reference form is required.

    #### Single elements

    A field that refers to one channel holds a Reference of type `channel`:

    ```json
    {
    "type": "biochemical_metadata",
    "channel_info": [
        {"channel": "01bd1e89", "entities": [{"name": "Lamin B1"}]},
        {"channel": "e5ffac50", "entities": [{"name": "DAPI"}]}
    ]
    }
    ```

    To reference a channel declared in another document, use the full form with a [Path](rfcs:rfc8:path-interface):

    ```json
    {"channel": {"type": "channel", "ref": "01bd1e89",
                "path": {"type": "zarr", "format": "relative", "href": "./raw"}}}
    ```

    Intervals and other elements are referenced the same way:

    ```json
    {
    "type": "https://example.org/dev/stage",
    "intervals": [
        {"interval": "19833df7", "stage": "ZFS:0000011"},
        {"interval": "6d420f8d", "stage": "ZFS:0000012"}
    ]
    }
    ```

    #### Whole coordinate sets

    A trait that holds one value per element MAY reference a Coordinates object (Reference of type `coordinates`) instead of referencing each element.
    The values are then aligned with the elements of that Coordinates object, and can be stored either inline or in a Zarr array.

    Inline values are listed in element order: the `i`-th value belongs to the `i`-th element.
    The number of values MUST equal the number of elements.

    ```json
    {
    "type": "https://example.org/stats/normalization",
    "coordinates": "b167dcde",
    "values": {"mean": [412.0, 380.5], "std": [88.1, 75.3]}
    }
    ```

    Values in a Zarr array are referenced with an RFC-8 Path of type `zarr`.
    For a Coordinates object with `elements`, the array's shape MUST equal the sizes of the axes in `referenced_axes`, in the same order.
    The value for a combination of indices is then read directly at those indices, which is equivalent to the element order defined above.
    When `referenced_axes` is empty, the array MUST have shape `[1]`.

    For a Coordinates object with `intervals`, the array MUST have shape `[number of intervals]`.
    The `i`-th value belongs to the `i`-th interval.

    ```json
    {
    "type": "https://example.org/stats/normalization",
    "coordinates": "7a1c4e02",
    "values": {
        "mean": {"type": "zarr", "format": "relative", "href": "./stats/mean"},
        "std":  {"type": "zarr", "format": "relative", "href": "./stats/std"}
    }
    }
    ```

    ```json
    {"type": "coordinates", "id": "7a1c4e02", "referenced_axes": ["c", "t"]}
    ```

    Here, `7a1c4e02` declares no elements; with 2 channels and 3 timepoints, `./stats/mean` has shape `[2, 3]` and `mean[c, t]` is the value for that channel and timepoint.

    A trait MAY define additional trailing dimensions for values that aren't scalar (e.g. a histogram per element).

    Value arrays SHOULD use a core Zarr data type, so that all readers can open them.

    #### Resolution

    References are resolved as defined in [RFC-8](rfcs:rfc8:reference-interface-resolution).
    An unresolvable reference invalidates only the entry or field that holds it. Readers SHOULD warn.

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
    | `"model"` | string | yes | Value MUST be `"RGB"`. |
    | `"components"` | object | yes | Maps `R`, `G` and `B` each to a Reference of type `channel`. Each component MUST be present exactly once, and the referenced channels MUST be distinct. |
    | `"color_space"` | string | no | One of `"srgb"`, `"srgb-linear"` or `"unknown"`, with the meanings of the [CSS Color Level 4](https://www.w3.org/TR/css-color-4/#predefined) predefined color spaces of the same name. When absent, the color space is unknown. |

    #### Rules

    - Components are display values. Readers SHOULD display them with one shared window covering the full range of the data type, unless separate rendering metadata specifies otherwise.
    - A node MAY carry several `color_image` traits, one per color image.
    - Readers that do not support this trait MAY display the referenced channels individually. The pixel values keep their meaning either way.
    - Transparency or validity masks SHOULD be stored as separate images (e.g. label images), not as color components.
    - Readers SHOULD treat an unrecognized `color_space` value as `"unknown"`.

    :::{dropdown} Example

    ```json
    {
    "type": "color_image",
    "model": "RGB",
    "components": {"R": "a1f03c27", "G": "5e9b21d4", "B": "c07d8e19"},
    "color_space": "srgb"
    }
    ```
    :::

    #### Future extensions

    Future versions MAY add values to `model` (e.g. `"RGBA"`), further `color_space` values (e.g. `"display-p3"`, `"a98-rgb"`), and fields for device-specific color profiles (e.g. ICC profiles), once there is a clear use case and, for profiles, a suitable way to reference binary files.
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

    When present, the trait MUST be carried by a node that declares channels, and MUST reference them as described in [Referencing elements, intervals and coordinates](#referencing-elements-intervals-and-coordinates).
    Readers that don't support the trait MAY ignore it; the pixel data keeps its meaning either way.

    #### Trait object

    | Field | Type | Required? | Notes |
    | - | - | - | - |
    | `"type"` | string | yes | MUST be `"biochemical_metadata"`. |
    | `"channel_info"` | array of Channel Biochemical Info entries | yes | One entry per described channel. Each entry references exactly one channel. Entries MAY appear in any order and need not cover every channel. Channels that share metadata (e.g. the components of a color image) each get their own entry. A channel MUST NOT appear in more than one entry. |

    #### Channel Biochemical Info entry

    | Field | Type | Required? | Notes |
    | - | - | - | - |
    | `"channel"` | Reference | yes | RFC-8 Reference to a coordinate element of type `channel`. |
    | `"entities"` | array of Entity objects | yes | The entities involved in producing and interpreting the signal. MAY be empty. |
    | `"relationships"` | array of Relationship objects | no | Relations between entities of this entry. |
    | `"signal_type"` | string | no | How the specimen produces the signal. See [Signal types](#signal-types). |
    | `"labeling"` | array of string | no | How the signal is associated with the specimen. See [Labeling](#labeling). |
    | `"description"` | string | no | Free text describing the channel. Readers SHOULD NOT parse it. |

    When a channel is one component of a color image, its entry describes the color image the channel belongs to, not the component alone (e.g. hematoxylin and eosin for each channel of an H&E RGB image).

    An empty `entities` array states that no specific entity is involved, as in a label-free channel whose contrast comes from the specimen as a whole.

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
    Where precision matters, `external_ids` SHOULD be used.
    Multi-word values are written in `kebab-case`, following the vocabulary rule of [RFC-15](rfcs:rfc15).

    ##### Roles

    | Role | Definition | Examples |
    | - | - | - |
    | `signal` | The entity that produces the detected signal. | DAPI, Alexa Fluor 555, GFP |
    | `target` | The entity to which the signal-producing entity is bound or attached. | DNA, Lamin B1 |
    | `observed-entity` | The structure, substance or process that the channel is used to observe. | nucleus, nuclear lamina, kinase activity |

    ##### Relations

    | Relation | Definition | Example |
    | - | - | - |
    | `binds` | The subject physically binds the object. | DAPI binds DNA |
    | `labels` | The subject is attached to, or marks, the object by any mechanism. | Alexa Fluor 555 labels anti-Lamin B1 |
    | `fused-to` | The subject is genetically fused to the object. | mEGFP fused-to H2B |
    | `located-in` | The subject is located in the object. | Lamin B1 located-in nuclear lamina |
    | `reports-on` | The subject's signal reflects the state of the object. | GCaMP reports-on calcium concentration |

    ##### Signal types

    | Signal type | Definition |
    | - | - |
    | `fluorescence` | The specimen emits optical light after excitation. |
    | `luminescence` | The specimen emits optical light without excitation, e.g. through a chemical reaction. |
    | `light-modulation` | The specimen alters incident optical light, e.g. by absorption, phase shift, scattering or birefringence. |
    | `x-ray` | The specimen emits or alters X-rays. |
    | `electron` | The specimen emits or alters electrons. |
    | `ion` | The specimen releases ions. |

    Optical light refers to the ultraviolet, visible and infrared range.

    `signal_type` complements the `signal` role: the role identifies the entity that produces the signal, and `signal_type` states how.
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
        "channel": "e5ffac50",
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
    "channel": "01bd1e89",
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
    "channel": "a3c71e09",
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
    "channel": "4c2e9b71",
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


    More complex setups, such as indirect immunofluorescence, FRET or genetically encoded sensors, may use the same structure, combining roles, relations and labeling values as needed.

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
~
