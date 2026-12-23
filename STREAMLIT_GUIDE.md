# Particle Toolkit 0.8.0 · Full analysis and batch exports

Ocean Institute · Stan Cummings · Brian 2026

## Capture directly with V-SCOPE

1. Connect the USB eyepiece, close other camera apps and open the local
   toolkit in your browser. Choose **Calibrate with camera** the first time
   you use an objective. Select **Start live**, allow camera access and
   check that the preview shows the microscope. Choose the USB eyepiece
   or **PC Camera** if your computer webcam is selected.
2. Select the **physical objective** on the microscope. Focus the 1 mm / 100
   micrometer with consecutive fine ticks visible. Choose **Use for
   calibration**. The dialog closes and saves a successful fit for this
   lens. Check the tick circles in the sidebar. If automatic measurement
   fails, reopen the camera, **Freeze** the slide and choose **Mark two
   ticks**. Click two tick centers on the same ruler, enter the number of
   10 µm gaps between them and choose **Save scale**.
3. Replace the ruler with your sample. Set the sample ID and treatment in
   the sidebar. Choose **Capture particle field → Start live**. Check the
   objective, focus and choose **Use for counting**. The original frame
   goes straight to the count and review controls. View zoom, rulers, grid
   and scale bar stay out of the recorded 1920 × 1080 PNG.
4. Repeat for separate fields of the same sample. **Fields to analyze**
   keeps camera batches separate by objective and device, with another
   option for uploads, practice images and saved photos. If the scale has
   changed since capture, verify it before applying it to earlier fields.
   A camera-bound scale requires the matching camera. Recalibrate on the
   new camera if needed. Two identical camera names can be hard to
   distinguish, so always check the preview and settings.
5. **Save the images before closing or reloading the tab.** Use **Original
   camera frames → Save PNG** for individual files. The results ZIP also
   contains the original camera frames for analyzed fields in **captures/**
   alongside the annotated PNGs. **run_settings.json** records the lens,
   capture time, camera label, device key and calibration at capture. Save
   reviewed examples to keep their marks in the local library. Remove the
   previous fields before starting a different sample on the same lens.

Camera access starts only after you select **Start live**. The microphone
stays off. If the browser cannot supply the full resolution, try the USB
camera in a browser that supports it or use the file workflow below.

## Calibrate from an existing slide photo

1. Photograph Brian’s **1 mm / 100** stage micrometer. Each fine gap is
   **0.01 mm = 10 µm**. Use the same objective, direct USB camera, adapter,
   zoom and 1920 × 1080 capture settings you use for particle fields.
   Center a sharp row of fine ticks across the wide side of the frame.
2. Under **Calibration → Objective**, choose the actual lens. Open
   **Calibrate … from a slide photo** and upload a PNG, JPEG, WebP or TIFF
   of the ruler, up to 12 MiB. Keep the separate **Upload fields** control
   for samples. The app automatically measures the pitch in original pixels,
   divides 10 µm by that pitch and saves the result for the selected lens.
3. Check the circles on the preview against the centers of consecutive
   fine ticks. Confirm the scale against a second span before reporting
   results. If the fit looks wrong, use Particle Studio to restore an earlier
   calibration or mark two tick centers and count the gaps between them.
   A failed upload leaves the previous scale in place.
4. Repeat for each lens. On later visits, select the objective to use its
   saved scale. Both apps share the same local reference library. Back up
   its **calibrations** folder with the original photographs. Recalibrate if
   your camera setup or zoom changes.

## Starting scales

The supplied 4× setting comes from Brian’s stage micrometer. Each fine
interval spans about 22.03 pixels. Other objectives use the current 4×
scale multiplied by 4 and divided by their nominal power until they have
their own measurement. Updating 4× changes only those estimates and the
4× setting itself. Previously measured lenses keep their own scales.

| Objective | µm per original pixel | Basis | 50-pixel span |
|---|---:|---|---:|
| 4× | 0.454 | Measured | 22.7 µm |
| 10× | 0.1816 | Estimated from 4× | 9.08 µm |
| 40× | 0.0454 | Estimated from 4× | 2.27 µm |
| 100× | 0.01816 | Estimated from 4× | 0.908 µm |

Extra decimals preserve the conversion. They do not establish optical
resolution or measurement accuracy. Check each additional objective with
a stage micrometer before relying on the results. **Manual calibration**
accepts a directly measured scale and its corresponding dimensions.
**Uncalibrated · pixels** turns physical units off. Concentration estimates
remain unavailable for scales derived from the 4× measurement.

## Measure the particle fields

1. Use original, unresized 1920 × 1080 images from the same USB camera,
   camera position and capture settings. Choose a clean frame without
   overlays. For uploaded files, the app checks dimensions but cannot
   verify the camera or detect a crop resized back to 1920 × 1080.
2. Capture or upload fields from one sample and one objective. If the
   practice option remains checked, turn it off. For a saved field with
   a different objective or calibration, check its previous scale. Override only if the
   saved objective was wrong or you have a verified replacement scale.
3. Check the marks. The **Particle sizes** or **Estimated sizes** table
   updates after edits. Mark 3 means candidate 3. M1 means the first
   manually added or restored center. Maximum Feret is the longest straight
   span across the outline in µm. Equivalent diameter is the diameter of
   a circle of equal area. Area is measured in µm². The diameter filter
   uses equivalent diameter. Its default 3–150 pixel range and your marks
   stay in original image coordinates when switching between USB presets.
4. Download the results ZIP. **particle_centers.csv** lists all accepted
   marks, including clicks. **particles.csv** lists detections and keep flags.
   **field_summary.csv** includes measured and unresolved counts plus medians
   over measured objects. All three calibrated CSVs identify the objective,
   scale, calibration ID, source and estimated status. Saved slide measurements
   also include the pitch, interval count, method, date and slide pixel hash.
   **run_settings.json** records the capture dimensions and slide filename.

For outlined objects, measurements use the detected mask and outer pixel
edges. The center detectors, clicked additions and restored centers instead
use a separate grayscale boundary estimate on the original image. Shared,
edge-clipped or missing boundaries in this estimate leave the size blank.
Number-only additions stay in counts without any invented dimensions.
Reopening saved center labels can yield different sizes from a previously
segmented outline. Keep the original results ZIP for the original measurements.
Check touching particles, faint edges and debris visually. One merged shape
can resemble a single large particle. A scale calibration alone cannot verify
the detector or a concentration. The latter has separate review, geometry
and sample checks.

## Click corrections and a trainable reference library

Open CLICK_CORRECT_AND_TRAIN.md for the complete workflow.

1. Stop the old toolkit with Ctrl+C, extract this ZIP, and run Run_Windows.cmd.
2. Click particles directly on the image to select, unselect or add missed centers.
   Zoom, Undo click, Select all and Unselect all are available.
3. Confirm the review, enter the food/particle name and slide/session group, and
   use **Save corrected example**. Original photos, positions and counts persist
   in your home folder's Brian_Particle_Toolkit_Data/reference_library directory.
4. Optionally add the 30 published CIDACC reference examples (20 training,
   5 validation, 5 reserved test) using the library import button.
5. Use **Train new reference model** once training and validation material is ready.
   Select the new candidate under **My reference-library detector (experimental)**.
   Saving a correction alone does not change the model.

The point model predicts centers. A separate sizing step estimates boundaries
for calibrated images. The model uses validation to choose settings and leaves
test photos unused. The small starter
library demonstrates the workflow; Brian's real food/camera need their own labels.
Python 3.14 runtime requirements now include scikit-learn 1.8.0 for local training.

## Previous version 0.2.0: trained pilot and count correction controls

1. Stop any older copy of this toolkit with Ctrl+C in its command window.
2. Extract the complete new ZIP and run Run_Windows.cmd.
3. Under Find particles using, choose **Trained Chlorella detector (pilot)**.
4. Choose an included **Held-out Chlorella test** image or upload a photograph.
5. Review the result. **Unselect all** clears all automatic selections and manual
   additions, resets the count to zero and hides selected outlines. **Select all**
   restores the automatic detections. Expand the review table to choose individual
   detections, or use the new click editor. Rejected outlines are hidden unless enabled.

The supplied model is already trained. It runs locally on a CPU and needs neither
an AI subscription nor a separate training installation. A new image can take
several seconds to analyze; changing selections reuses the cached prediction.
The launcher now skips Streamlit's first-use email prompt.

Training used 324 published Chlorella images; 70 different images selected settings
and 70 further images were reserved for testing. Mean count error on the final
test was 1.20 particles/image versus 8.89 for the original intensity method.
Strict object-matching precision was 66% and recall 51%, so the model still makes
substantial errors and requires human review. It has not been validated on Brian's
camera, marine food, physical cell sizes or sample concentration.

See models/EVALUATION_REPORT.md for the measured results, training/TRAINING_GUIDE.md
for the data collection and labeling plan, and the separate CIDACC_Training_Samples.zip
for 464 labeled photographs. The original three examples are training images, not
independent tests. Six additional test examples are included and labeled as such.

Keep/reject edits and clicked center locations are exported. The legacy numeric-only
manual count still has no locations; it cannot be used as training material.

This local Python application imports microscope photographs, finds visible
particles, outlines and numbers candidate objects, measures their projected size,
and exports reviewed counts. It can estimate particles/mL when a calibrated image,
known chamber depth and valid sampling protocol are supplied. It does not identify
algae species, determine whether an object is food, measure biomass, or prove that
an animal ate a missing particle. This is a prototype, not a validated instrument.

## Run on Mac or Windows

Windows with Python 3.14: extract the entire ZIP and double-click
`Run_Windows.cmd`. It finds its own folder, creates a separate `.venv314`
environment, installs requirements on first use and opens the app. Keep its
window open while using the app. See START_HERE_WINDOWS.txt. The pandas
dependency was updated to 2.3.3 for Python 3.14 compatibility.

The manual Python 3.12 instructions below are still available for users who
already have that version. A Python 3.14 installation does not satisfy a
command that explicitly requests `py -3.12`.

Install Python 3.12 (64-bit), unzip this folder, and open Terminal or PowerShell in
the folder. Dependencies require internet for initial installation. Routine analysis
runs locally; no image-analysis service or API key is used.

Mac:
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run app.py --server.address localhost --browser.gatherUsageStats false
```

Windows PowerShell (activation is unnecessary):
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py --server.address localhost --browser.gatherUsageStats false
```

The application opens in your browser. Stop it with Ctrl+C in the terminal.
The live workflow was tested on Linux in Chromium with a simulated video
stream. Native Mac and Windows drivers and the physical USB camera still
need testing. You can always import saved photos without connecting a camera.

## Try it now

The built-in synthetic image contains 12 separate particles inside the blue frame.
It tests software mechanics only. Do not use it as biological validation.

Three real CIDACC Chlorella images and their published bounding-box annotations
are included. Select them in the app's practice-image menu. Try Color saturation
for these pigmented algae: grayscale thresholding may detect their grid instead.
Color can still miss pale cells and detect colored debris. Annotations refer to
the entire image, whereas this app counts only inside its blue frame.
For image_10, try Color saturation, manual threshold 0.200, minimum diameter
6 pixels, maximum 70 pixels, background correction off and 10% inset. That
setting finds its 3 annotated cells in the frame. It finds only 1 of 3 annotated
cells in image_101: a deliberate example of why review and food-specific validation
are essential. Color-based outlines may measure only pigmented interiors, so
do not interpret their areas as full cell sizes until boundaries are validated.

For more microscopy practice images, see PRACTICE_SOURCES.md. Leave calibration
at zero for any image lacking a trustworthy physical scale. Published images use
different cameras and optics; Brian's µm/pixel calibration cannot be applied to them.

## Workflow for an experiment

1. Start with one defined microalgal food. Establish whether the counting unit is
   an individual cell, colony or food aggregate. Record that definition. Size and
   darkness alone cannot distinguish food from feces, detritus, bubbles or dust.
2. Photograph a stage micrometer with the same objective, camera adapter, capture
   resolution and digital zoom used for samples. Measure a known distance in the
   ORIGINAL image pixels. µm/pixel = known µm / measured pixel distance. Check a
   second span. Save the reference photo and calibration profile for each setting.
   The eyepiece's visible field and screen enlargement are not the camera calibration.
3. Use a chamber with verified depth and its correct coverslip. An Improved
   Neubauer hemocytometer at 0.100 mm depth is a reasonable first choice for small,
   sufficiently concentrated algae. The chamber is empty; buy or obtain the food
   suspension separately. For sparse samples, a larger-volume counting method may
   be needed. Check objective working distance and resolve the smallest target cells.
4. Mix the sample gently, record any dilution, load correctly without bubbles, and
   use a consistent timing/focus protocol agreed with the mentor. Chamber depth is
   not the microscope's depth of field. A single focal plane may miss cells above
   or below it. Verify how particles throughout the counted column are detected;
   do not assume they all settle, especially motile cells.
5. Take systematically spaced, nonoverlapping fields. Do not choose only dense or
   clear fields. A practical pilot is 5–10 fields per loading and multiple fresh
   loadings; increase sampled volume if counts are sparse or variable. Images from
   one loading are subsamples, not independent biological replicates.
6. Import one sample/replicate/time point at a time. Use original PNG or TIFF if
   available, not screenshots. This prototype accepts 8-bit images; multi-frame
   TIFFs and high-bit-depth images require documented preparation first.
7. Set diameter limits appropriate to the actual food and optical resolution.
   The defaults are demonstrations, not validated food-size cutoffs. Tune threshold
   on pilot images, then hold an agreed method constant across treatments/timepoints.
   Optional background correction and watershed separation need visual review.
8. Inspect the numbered outlines; reject debris or incorrect splits with Keep,
   and add missed particles with clicks. Number-only additions have no measured size.
   The blue frame uses a centroid-in-frame rule; compare manual and automatic counts
   using that SAME boundary rule. An outer guard region reduces edge truncation.
9. Enter depth and dilution only after verifying the sampling geometry. Export the
   ZIP containing field summaries, object measurements, annotated images and settings.
   Preserve originals separately. The SHA-256 hash links each result to its input.

## Concentration calculation

For one well-mixed sample and nonoverlapping fields of the same chamber depth:

    sampled_volume_mL = sum(counted_area_mm2) × depth_mm / 1000
    particles_per_mL_original = sum(reviewed_counts) / sampled_volume_mL × dilution_factor

Example: 80 particles in 1.0 mm² at 0.100 mm depth represent 0.0001 mL,
giving 800,000 particles/mL before dilution correction. One part sample plus
nine parts diluent is dilution factor 10, not 9.

Counts per photograph, concentration, whole-slide total and tank total are different
measurements. A regular wet mount with unknown depth supports visible-image counts
and calibrated projected areas, but not a defensible concentration from area alone.
If a representative concentration and tank water volume are known, tank particle
number can be estimated as particles/mL × water volume in mL. This extrapolation
requires representative mixing and is not an exact census or food mass estimate.

For a known-depth chamber, a whole loaded-volume estimate would use the diluted
concentration (before dilution correction) × the actual loaded volume. The prototype
reports sampled volume and original-sample concentration; it does not assume a total
slide or tank volume.

## Validate before collecting research results

- Manually label real images spanning low/high counts, debris, uneven light and
  clumps. Use some images to tune settings and separate images to evaluate accuracy.
- Compare object locations as well as totals: false positives and missed objects
  can cancel to yield a misleadingly correct total. Report count bias, absolute
  errors and variation across chamber loads; choose acceptance criteria with the
  mentor before analyzing experimental outcomes.
- Fiji/ImageJ is useful for manual marking and a separate analysis comparison.
  Agreement with another automatic algorithm is not ground truth. A reviewed
  manual reference remains necessary.
- Photograph a blank chamber/seawater sample to expose background detections.
- Check dilution proportionality using the same food and repeat loading. These
  checks assess the measurement workflow, not just the software.
- Use animal-free controls with the same water, food, pump and timing. Particle
  loss may reflect settling, walls, fragmentation, aggregation or pump effects.
  A decrease alone does not establish ingestion or absorption by the animal.

## Current limits and next build

Features include live camera capture, image import, micrometer calibration, intensity or saturation segmentation, optional
background subtraction and watershed, centroid counting frame, projected area
and equivalent circular diameter, maximum Feret diameter, direct USB objective
presets, click corrections, persistent point-reference
labels and optional local point-model training, pooled
concentration, duplicate-file detection, provenance and CSV/PNG/JSON exports.

Not implemented: grid-line removal, automatic focus quality assessment, species or
food/debris classification, focal-stack deduplication, tiled-slide stitching,
external profile import, quantified
measurement uncertainty, temporal charts or control-corrected clearance rates.

IMPORTANT: gridded chambers may defeat simple thresholding. Use a valid clear field
within the known-depth counting plateau, or develop a verified grid-aware method
from actual chamber photographs. Do not mask grid lines and silently divide by
the unadjusted area. Keeping all grid lines outside the blue frame may not be
possible at a given magnification; if so, this version needs adaptation.

Python is recommended for this custom workflow. scikit-image handles segmentation
and measurements, NumPy/SciPy handle arrays and calculations, pandas handles tables,
and Streamlit supplies a local interface. ImageJ is optional and not a runtime
dependency. Consider learned segmentation only if the reviewed classical method
fails on representative images, and only with suitable labeled training data.

## Tests

```bash
python -m pip install pytest
python -m pytest -q
```

Tests cover known-count synthetic images, touching particles, calibration units,
frame boundaries, empty images, clipped objects, dilution and invalid volumes.
They do not establish performance on real algae. See VALIDATION.md for the
executed checks and limits.
