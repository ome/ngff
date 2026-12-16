(resources-tools)=
# Tools

A list of tools and libraries with OME-Zarr support. These are developed by various members of the NGFF community. If you think your tool/library should be listed here, please [open a pull request](https://github.com/ome/ngff).

For tools supporting the core Zarr specification, agnostic to NGFF, see the [Zarr documentation](https://zarr.dev/implementations/).

While some tools would fit multiple categories, we assigned each tool to a single candidate best matching category.

## Contents

- [Tools](#tools)
  - [Contents](#contents)
  - [Tools with a graphical interface](#tools-with-a-graphical-interface)
    - [Zarr viewers](#zarr-viewers)
    - [Zarr converters (with a UI)](#zarr-converters-with-a-ui)
  - [Tools for the programmatically inclined](#tools-for-the-programmatically-inclined)
    - [Zarr converters](#zarr-converters)
    - [Zarr readers \& writers](#zarr-readers--writers)
    - [Zarr validation](#zarr-validation)
  - [Rendering libraries](#rendering-libraries)


## Tools with a graphical interface

### Zarr viewers

Want to view a Zarr? Use one of these.

[Check this out](https://ome.github.io/ome-ngff-tools/) to see viewer compatibility with various OME-Zarr features & versions.

| Name    | Link | Description |
| -------- | ------- | ------- |
| 3D Slicer (SlicerOMEZarr) | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://www.slicer.org" alt="3D Slicer logo" width="30" height="30">](https://github.com/fideus-labs/SlicerOMEZarr) | SlicerOMEZarr is a [3D Slicer](https://www.slicer.org/) extension for loading and saving local or remote OME-Zarr images, labels and time series, built on [ngff-zarr](https://github.com/fideus-labs/ngff-zarr) |
| AGAVE | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://www.allencell.org" alt="AGAVE logo" width="30" height="30">](https://www.allencell.org/pathtrace-rendering.html) | Desktop application for viewing multichannel volume data powered by your GPU |
| FIJI (MoBIE) | [<img src="https://ome.github.io/ome-ngff-validator/MoBIE.jpeg" alt="MoBIE logo" width="30" height="30">](https://mobie.github.io/) | MoBIE is a [FIJI](https://fiji.sc/) plug-in for exploring and sharing big multi-modal image and associated tabular data |
| FIJI (BigDataViewer) | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://fiji.sc/" alt="FIJI logo" width="30" height="30">](https://imagej.net/plugins/bdv/) | BigDataViewer ships with [FIJI](https://fiji.sc/) and opens local or remote OME-Zarr via its HDF5/N5/Zarr/OME-NGFF Viewer, with support for multiscale pyramids and labels |
| FIJI (BigVolumeBrowser) | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://fiji.sc/" alt="FIJI logo" width="30" height="30">](https://imagej.net/plugins/bigvolumebrowser) | [FIJI](https://fiji.sc/) plugin for 3D vieweing and rendering of multiple (local and remote) multiscale datasets and labels, via n5-viewer and ome-zarr-fiji backends. |
| FIJI (n5-ij) | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://fiji.sc/" alt="FIJI logo" width="30" height="30">](https://github.com/saalfeldlab/n5-ij) | n5-ij is a [FIJI](https://fiji.sc/) plug-in for loading and saving image data to OME-Zarr and other formats supported by the N5 API |
| FIJI (ome-zarr-fiji) | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://fiji.sc/" alt="FIJI logo" width="30" height="30">](https://github.com/BioImageTools/ome-zarr-fiji-java) | ome-zarr-fiji is a [FIJI](https://fiji.sc/) plug-in offering drag & drop / copy & paste handlers for OME-Zarrs data.|
| ITKWidgets | [<img src="https://raw.githubusercontent.com/InsightSoftwareConsortium/itkwidgets/main/docs/_static/itkwidgets_logo.png" alt="ITKWidgets logo" width="30" height="30">](https://github.com/InsightSoftwareConsortium/itkwidgets) | Python tool for interactively viewing images (ex. in Jupyter) |
| Kiln | [<img src="https://github.githubassets.com/favicons/favicon.svg" alt="kiln logo" width="30" height="30">](https://github.com/MPanknin/kiln-render) | A WebGPU-native out-of-core rendering system for virtualized volumetric data |
| Microscopy Image Browser 3 (MIB3) | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://mib.helsinki.fi" alt="MIB logo" width="30" height="30">](https://mib.helsinki.fi) | Desktop application (MATLAB or standalone) for segmentation and analysis of multidimensional microscopy data. Opens local or remote Zarr v2/v3, converts images to OME-Zarr, and segments OME-Zarr pyramids larger than RAM directly from disk |
| Microscopy Nodes |[![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/aafkegros/MicroscopyNodes) | [Blender](https://www.blender.org/) add-on for visualizing high-dimensional microscopy data |
| napari | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://napari.org/" alt="napari logo" width="30" height="30">](https://github.com/ome/napari-ome-zarr) | [napari](https://napari.org/) plug-in for viewing Zarr |
| Neuroglancer | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://google.com" alt="Neuroglancer logo" width="30" height="30">](https://github.com/google/neuroglancer) | A browser-based volume viewer |
| Odon | [<img src="https://github.githubassets.com/favicons/favicon.svg" alt="Odon logo" width="30" height="30">](https://github.com/alexcoulton/odon) | A spatial proteomics OME-Zarr viewer built in Rust.|
| QuPath  | [<img src="https://avatars.githubusercontent.com/u/21292410?s=200&v=4" alt="QuPath logo" width='30' height='30'>](https://github.com/qupath/qupath) | Open source software for digital pathology image analysis |
| syGlass | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://www.syglass.io/" alt="syGlass logo" width="30" height="30">](https://www.syglass.io/) | A VR desktop application for visualizing and segmenting 3D image data, with OME-Zarr streaming support. |
| Vitessce | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://vitessce.io/" alt="Viv logo" width="30" height="30">](https://github.com/vitessce/vitessce) | Framework for visualization of spatial single-cell data, built using [Viv](https://github.com/hms-dbmi/viv). |
| Vizarr | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://vitessce.io/" alt="Viv logo" width="30" height="30">](https://github.com/hms-dbmi/vizarr) | Web app for viewing multi-scale, multiplexed OME-Zarr images (incl. HCS), built using [Viv](https://github.com/hms-dbmi/viv). |
| Avivator | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://vitessce.io/" alt="Viv logo" width="30" height="30">](https://avivator.gehlenborglab.org/) | Demo website that showcases the [Viv](https://github.com/hms-dbmi/viv) rendering library. |
| Vol-E | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https%3A%2F%2Fwww.allencell.org%2Fpathtrace-rendering.html" alt="Vol-E logo" width="30" height="30">](https://vole.allencell.org/) | A browser-based volume viewer |
| WEBKNOSSOS | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://home.webknossos.org/" alt="WEBKNOSSOS logo" width="30" height="30">](https://home.webknossos.org/) | An open-source tool for annotating and exploring large 3D image datasets |


### Zarr converters (with a UI)

Want to convert your file to Zarr? Use one of these tools that has a user interface.

| Name    | Link | Description |
| -------- | ------- | ------- |
| NGFF-Converter | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/glencoesoftware/NGFF-Converter) | A desktop application for conversion of bioimage formats into OME-Zarr or OME-TIFF. |

## Tools for the programmatically inclined

### Zarr converters

Want to convert from a different file format to a Zarr? Use one of these tools.

Check out the [readers and writers below](#zarr-readers--writers) to interact with Zarrs in others ways as well conversion.

| Name    | Link | Description |
| -------- | ------- | ------- |
| BatchConvert | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/Euro-BioImaging/BatchConvert) | A Nextflow based command-line tool that wraps bioformats2raw for parallelised conversion of image data collections to OME-Zarr. |
| bioformats2raw | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/glencoesoftware/bioformats2raw) | Java application to convert image file formats, including .mrxs, to an intermediate Zarr structure compatible with the OME-Zarr specification. |
| BioIO Conversion | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https%3A%2F%2Fwww.allencell.org" alt="BioIO logo" width="30" height="30">](https://github.com/bioio-devs/bioio-conversion) | CLI & scripting tool for easily converting images to OME-Zarr. Requires [bioio-ome-zarr](https://github.com/bioio-devs/bioio-ome-zarr)  |
| EuBI-Bridge | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/Euro-BioImaging/EuBI-Bridge) | A tool for distributed conversion of microscopic image collections into the OME-Zarr format. |
| ITKIOOMEZarrNGFF | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/InsightSoftwareConsortium/ITKIOOMEZarrNGFF) | An ITK external module for IO of images stored in OME-Zarr file format. | Reading & Writing |
| kfb2zarr | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/camlloyd/kfb2zarr) | Convert KFBio whole slide images (.kfb, .kfbf) to OME-Zarr. |
| multiscale-spatial-image | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/spatial-image/multiscale-spatial-image) | Generate a multiscale, chunked, multi-dimensional spatial image data structure that can serialized to OME-Zarr. | Reading & Writing |
| nd2 | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/tlambert03/nd2) | A Python library for reading nd2 files with native export to OME-Zarr, supporting multi-well plates and complete metadata preservation. |
| Nextflow (nf-omezarr) | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://www.nextflow.io/g" alt="Nextflow logo" width="30" height="30">](https://github.com/JaneliaSciComp/nf-omezarr) | A Nextflow pipeline for converting directories of images to OME-Zarr using bioformats2raw |
| nifti-zarr-py | <a href="https://nifti-zarr.lincbrain.org/python-package/"><img src="https://avatars.githubusercontent.com/u/155756215" alt="NIfTI-Zarr logo" width="30" height="30"> | A Python implementation of the [nifti-zarr](https://nifti-zarr.lincbrain.org/specification/) specification, converting between NIfTI and NIfTI-Zarr (an OME-Zarr format carrying NIfTI metadata) and reading NIfTI-Zarr directly. |
| zarrsmith | [<img src="https://raw.githubusercontent.com/embl-mif/zarrsmith/main/zarrsmith/napari/resources/zarrsmith-icon.svg" alt="ZarrSmith logo" width="30" height="30">](https://github.com/embl-mif/zarrsmith) | A Python package for reading microscopy datasets, building multiscale pyramids, writing OME-Zarr, and working with those datasets from Python, the command line and napari. |
| stack-to-chunk | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://stack-to-chunk.readthedocs.io) | A Python library to convert stacks of 2D images to OME-Zarr with minimal memory use and maximum concurrency. |
| stack_to_multiscale_ngff | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/CBI-PITT/stack_to_multiscale_ngff) | A tool for converting multi-terabyte stacks of images into a multiscale OME-Zarr. |

### Zarr readers & writers

Want to read or write a Zarr? Use one of these tools.

[Check this out](https://github.com/jwindhager/ome-ngff-readers-writers/) to see reader/writer compatibility with various OME-Zarr features & versions.

| Name    | Link | Description |
| -------- | ------- | ------- |
| acquire-zarr | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/acquire-project/acquire-zarr) | Streams image data to chunked, compressed, multiscale OME-Zarr through C and Python APIs, using filesystem or S3-compatible storage. Random-access writing is not supported. |
| bfio | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/PolusAI/bfio) | A Python interface to Bioformats using jpype for direct access to the library. |
| bia-zarr | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/BioImage-Archive/bia-zarr) | A Python library for reading, writing, and manipulating OME-Zarr datasets, including thumbnail generation and OME-Zarr type detection. |
| Bio-Formats | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/ome/bioformats) | A standalone Java library for reading and writing life sciences image file formats. Requires [OMEZarrReader](https://github.com/ome/ZarrReader) |
| BioIO | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https%3A%2F%2Fwww.allencell.org" alt="BioIO logo" width="30" height="30">](https://github.com/bioio-devs/bioio) | Image/Metadata Reading Writing for Microscopy Images in pure Python. Requires [bioio-ome-zarr](https://github.com/bioio-devs/bioio-ome-zarr) (formerly [AICSImageIO](https://github.com/AllenCellModeling/aicsimageio))  |
| clearscale | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/ilastik/clearscale) | Python library for handling OME metadata without learning the spec |
| ez-zarr | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/fmicompbio/ez_zarr) | A Python and R package for reading and plotting OME-Zarr images. |
| iohub| [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/czbiohub-sf/iohub) | Pythonic and parallelizable I/O for N-dimensional imaging data with OME metadata |
| ngff-zarr | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/fideus-labs/ngff-zarr) | A lean and kind Open Microscopy Environment (OME) Next Generation File Format (NGFF) Zarr implementation. |
| ngio | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://biovisioncenter.github.io/ngio/stable/) | Python package for bject-based API for opening, exploring, and manipulating OME-Zarr images and high-content screening (HCS) plates |
| ome-writers | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/pymmcore-plus/ome-writers) | A Python library for streaming acquisition data to OME-Zarr or OME-TIFF, supporting multiple array backends. |
| ome-zarr-py | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/ome/ome-zarr-py)| A Python library for reading and writing multi-resolution images stored as Zarr filesets, according to the OME-Zarr spec. |
| Zarr.NET | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/BiologyTools/Zarr.NET) | A native .NET library for reading and writing Zarr microscopy data. |

### Zarr validation

Want to validate a Zarr? Use one of these.

| Name    | Link | Description |
| -------- | ------- | ------- |
| ome-ngff-validator | [<img src="https://www.openmicroscopy.org/img/logos/ome-logomark.svg" alt="OME NGFF Validator logo" width="30" height="30">](https://ome.github.io/ome-ngff-validator/) | Web page for validating OME-Zarr files. |
| ome-zarr-models | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/ome-zarr-models/ome-zarr-models-py) | Python package and command line interface that can validate OME-Zarr files |
| yaozarrs | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/imaging-formats/yaozarrs) | Bottom-up python library with models and CLI for creating & validating OME-Zarr groups and documents with optional extras for array-backend-agnostic I/O |

## Rendering libraries

Libraries that support the rendering and navigation of OME-Zarr data, but that are not themselves applications with a graphical user interface.

| Name    | Link | Description |
| -------- | ------- | ------- |
| OMEZarrTileSource | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/TissUUmaps/OMEZarrTileSource) | An OpenSeadragon tile source for the OME-Zarr bioimage file format. |
| ome-zarr.js | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/BioNGFF/ome-zarr.js) | A JavaScript library for simple rendering of thumbnails and images. |
| idetik | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/chanzuckerberg/idetik) | A library for building web-based image viewers. |
| Viv | [<img src="https://www.google.com/s2/favicons?sz=256&domain_url=https://vitessce.io/" alt="Viv logo" width="30" height="30">](https://github.com/hms-dbmi/viv) | A JavaScript library that provides DeckGL-compatible layers for rendering OME-Zarr images on the web. |
| Pluot | [![image](https://github.githubassets.com/favicons/favicon.svg)](https://github.com/keller-mark/pluot) | Rust and WebGPU-based rendering of OME-Zarr images with bindings to JavaScript/React, Python, and R. |
