(topic-ops)=

# Optical Pooled Screening

Optical Pooled Screening (OPS) links genetic perturbations, such as pooled CRISPR knockouts, to cellular phenotypes measured by microscopy. Each cell's perturbation is read out in situ by sequencing-by-synthesis (SBS) imaging, so a single screen combines several imaging modalities and rounds over millions of cells. Several OPS pipelines and data portals now use OME-Zarr as their image format.

## Example

<p><em>Note: expanding this loads real OME-Zarr data hosted on object storage.</em></p>
<details id="topic-example">
<summary>Load example</summary>
<div id="topic-viewer-container"></div>
</details>
<script>
document.getElementById("topic-example").addEventListener("toggle", function () {
  if (this.open && !this.dataset.loaded) {
    this.dataset.loaded = "true";
    var iframe = document.createElement("iframe");
    iframe.src = "https://biongff.github.io/vizarr/?source=https://ops-explorer-public.s3.amazonaws.com/leonetti_ops/ops_data_portal_submission/v2.0.20260724/atlas/examples.zarr/actin_filament_FastAct_SPY555_Live_Cell_Dye/AQP7/ACACCCCGAT/1.zarr";
    iframe.width = "100%";
    iframe.height = "600px";
    iframe.style.border = "none";
    document.getElementById("topic-viewer-container").appendChild(iframe);
  }
});
</script>

The example is a single-cell crop from the A549 perturbation atlas of [Liu et al.](https://doi.org/10.64898/2026.06.01.728087), shown in Vizarr. The same dataset can be [checked in the OME-NGFF validator](https://ome.github.io/ome-ngff-validator/?source=https://ops-explorer-public.s3.amazonaws.com/leonetti_ops/ops_data_portal_submission/v2.0.20260724/atlas/examples.zarr/actin_filament_FastAct_SPY555_Live_Cell_Dye/AQP7/ACACCCCGAT/1.zarr), [opened in the Biohub image viewer](https://biohub.ai/image-viewer/?v=0&src=s3%3A%2F%2Fops-explorer-public%2Fleonetti_ops%2Fops_data_portal_submission%2Fv2.0.20260724%2Fatlas%2Fexamples.zarr%2Factin_filament_FastAct_SPY555_Live_Cell_Dye%2FAQP7%2FACACCCCGAT%2F1.zarr&title=AQP7&x=174&y=174&z=0&t=0&xy=-8.9_159.1_-2.6_101.8&c=1-ffffff--0.5_0.85_-2_3.4*1-ffffff--0.5_0.85_-2_3.4*1-00ff00-111.325_478.643_0_1914.572*0-ffa500-0_922_0_3688*0-0000ff-0_50_0_200*0-ff69b4--1_3_-4_12&lod=0) or [explored in OPS Explorer](https://biohub.ai/ops-explorer?collection=6a3f8b91-1c5e-4d3a-9b4c-f7e0a2d8b6f3).

## Links

- [OPS Explorer](https://biohub.ai/ops-explorer) - Biohub's open-access portal for optical pooled screens, serving images as OME-Zarr. It hosts the Liu et al. atlas ([bioRxiv, 2026](https://doi.org/10.64898/2026.06.01.728087)) and the Brieflow screen below.

- [CZI OPS Schema](https://github.com/chanzuckerberg/ops-schema), particularly the part about [Zarr images](https://github.com/chanzuckerberg/ops-schema/blob/main/standards%2Fops%2F0.1.0%2Fzarr-images.md) in the [OPS Data Standard](https://github.com/chanzuckerberg/ops-schema/blob/main/standards/ops/0.1.0/schema.md) creates a flavour of OME-Zarr for OPS data.

- [Brieflow](https://github.com/cheeseman-lab/brieflow) - Pipeline for fixed-cell OPS analysis ([Di Bernardo et al., Nat Commun 17, 6997 (2026)](https://doi.org/10.1038/s41467-026-73643-7)). OME-Zarr is the default output format since [v1.5.1](https://github.com/cheeseman-lab/brieflow/releases/tag/v1.5.1).

- [SCALLOPS](https://github.com/Genentech/scallops) - Genentech's OPS analysis library, writing images as OME-Zarr.

- [sp-ops](https://github.com/scverse/sp-ops) - Prototype OPS schema built on SpatialData (which stores images as OME-Zarr), using RFC-8 collections.

- [How to build HCS zarrs with multiple image "types" per FOV](https://forum.image.sc/t/how-to-build-hcs-zarrs-with-multiple-image-types-per-fov/119329/2) - image.sc discussion of how to fit OPS data (SBS cycles, phenotype and derived images per field) into OME-Zarr HCS plates.
