# Practice images, slides and NOAA data

Sources checked December 5, 2026. Prices and stock can change; verify at checkout.

## Downloadable microscope images

1. **CIDACC — Chlorella vulgaris Image Dataset for Automated Cell Counting**
   https://zenodo.org/records/13219972
   DOI: 10.5281/zenodo.13219972. Pistolas, Kyratzopoulou, Malletzidou, Nerantzis,
   Kiourt and Kazakis (2024). Dataset license: CC BY 4.0.
   Published package: 274.4 MB. Contains raw microscope images plus distinct-cell
   and cluster image subsets, with annotations. Start with distinct cells; the
   authors note that individual cells in clusters cannot be reliably counted.
   Use the original image, not an annotated rendering, as input. This is a useful
   software-development resource; it does not validate Brian's marine food or camera.
   Three unmodified images from the distinct/images subset, with their published
   bounding-box text files, are included under examples/cidacc. Their full source,
   creators, license and input hashes are in SOURCE_AND_LICENSE.json there.
   Paper: https://pmc.ncbi.nlm.nih.gov/articles/PMC11440301/

2. **Chlorella Dataset — Harvard Dataverse**
   https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/SMCEX6
   Five raw bright-field microscope JPEGs, reported at 40×, without object labels.
   A small starting set for practice; manually review and count the visible objects.
   Magnification alone does not establish µm/pixel. These Harvard files are linked
   for further exploration and are not included in this package.

3. **Verrucodesmus verrucosus microscopy dataset — Mendeley Data**
   https://data.mendeley.com/datasets/j7bm5fbz9m/1
   DOI: 10.17632/j7bm5fbz9m.1. 368 images and corresponding labels; CC BY 4.0.
   Useful for a later, more varied benchmark. Its species and imaging conditions
   differ from the food Brian will study.

None of these images inherits Brian's camera calibration. Do not infer particles/mL
without independently documented scale, sampled volume and counting protocol.

## Physical microscope slides and counting chamber

- **Carolina Marine Diatoms prepared slide**, item 295948.
  https://www.carolina.com/protists-microscope-slides/marine-diatoms-wm-microscope-slide/295948.pr
  A prepared sample for focusing, photography, outlining and counting practice.
  It is not liquid food and does not provide a known water volume or known count.
- **Home Science Tools mixed diatom slide**, SKU MS-DIATMIX.
  https://www.homesciencetools.com/product/diatoms-mixed-wm/
  Listed at $5.75 when checked. Same practice-only limitation.
- **Improved Neubauer counting chamber**, verified depth 0.100 mm, with the
  manufacturer's matching hemocytometer coverslip. Recommended starting chamber
  for sufficiently concentrated small microalgae; it contains no organisms.
  Manufacturer reference: https://hausserscientific.com/products/hausser_bright_line.html
  Hausser 3100 includes two cover glasses; 3110 is chamber only.
  A purchasable alternative is Labnique/Microyn's bright-line chamber, listed at
  $71.95 when checked:
  https://labnique.com/products/improved-neubauer-hemocytometer-cell-counting-chamber-with-bright-line
  Confirm included accessories and certified/declared depth before ordering.

A stage micrometer sets image length scale. A counting chamber sets sample depth.
A prepared algae slide supplies specimens for practice. They serve different jobs.

## The NOAA link supplied for this project

https://www.ncei.noaa.gov/erddap/tabledap/bedi_PMN.html

Dataset: NCCOS Phytoplankton Monitoring Network Data (bedi_PMN).
Its schema contains collection time, latitude/longitude, sample site, organism
name, relative abundance, cell count in cells/L, environmental measurements,
comments and quality flags. No microscope-image or image-URL field appears in
the published table schema. Therefore it is environmental reference data, not
an image-training collection or a calibration standard for Brian's camera.

A later Python module could retrieve regional observations through ERDDAP CSV
queries, retain quality flags, and plot site/time patterns. The schema's numeric
ranges include implausible environmental values, so filtering and quality review
are necessary. Do not treat missing counts as zero or relative-abundance categories
as numeric concentrations. Convert cells/L to cells/mL by dividing by 1000, and
compare only compatible organisms and sampling/counting protocols. These field
records should remain distinct from controlled feeding-experiment results.

## Methods references

- FAO, Hatchery culture of bivalves, section 3.3.3 (algal density):
  https://www.fao.org/4/y5720e/y5720e08.htm
  Use verified chamber geometry and dimensional analysis for conversions.
- ImageJ particle analysis:
  https://imagej.net/imaging/particle-analysis
- scikit-image watershed example:
  https://scikit-image.org/docs/stable/auto_examples/segmentation/plot_watershed.html
- scikit-image region measurements:
  https://scikit-image.org/docs/stable/auto_examples/segmentation/plot_regionprops.html
