# Particle Studio 0.8.0

## Repository download and validation

This repository distributes Particle Studio 0.8.0 as `Brian_Particle_Toolkit_v0_8_0.zip`. Open that file on GitHub and choose **Download raw file**, then extract the entire archive into a new folder. The launchers, source, examples, models and tests are in the extracted folder. Copies of selected guides are also available at the repository root.

The package records software checks using simulated 1920 x 1080 camera feeds in Chromium on Linux, including calibration, camera selection, review, saving and export. Earlier 0.7.0 checks included a Python 3.12 test suite and a supplied 4x micrometer photo. See [VALIDATION.md](VALIDATION.md) for methods, results and limitations; these records are not a claim that this repository upload was independently retested.

The recorded checks do not validate the physical camera, manufacturer USB driver, native macOS or Windows operation, or real-sample accuracy. Before collecting data, verify the live image and calibrate each objective with a known micrometer span; review detected centers and measurements before saving or reporting them.


Brian Kim · Ocean Institute filter-feeding project

Use **V-SCOPE Live** to bring the microscope into Particle Studio. Capture the stage micrometer once per objective. Then capture sample fields, check the detected particles and save their sizes in micrometers. The microscope, camera and local browser run on the same computer.

## Capture directly with V-SCOPE Live

1. Extract the whole archive into a new folder. Keep the previous copy and library. Run **Start_Studio_Windows.cmd** or **Start_Studio_macOS.command**. Leave the console open. First setup requires 64-bit Python 3.12–3.14 and internet access for NumPy and Pillow.
2. Plug in the USB eyepiece and close other camera apps, including standalone V-SCOPE. In Studio click **V-SCOPE Live → Start live** and allow camera access. Check the preview. Select **PC Camera** or your microscope’s camera if necessary.
3. Turn the nosepiece to **4×**, **10×**, **40×** or **100×**. Choose that lens in Studio. Put the 1 mm / 100 micrometer on the stage, select **Micrometer** and focus on the ruler. Each fine gap is 10 µm. Click **Use for calibration**. Studio saves a successful fit immediately. Check the highlighted tick centers and the reported scale. If needed, **Freeze → Mark two ticks** lets you enter the number of fine gaps between two centers.
4. Replace the micrometer with your sample at the same objective. Click **Switch to particles**. On later runs you can start directly in **Particles**. Check the objective, scale and field, then choose **Use for counting**. **Freeze** and **Resume live** are optional. Rulers, grid, scale bar, preview zoom and pan leave the original frame unchanged.
5. Check the thumbnail, enter the particle type and slide or session, and choose the split and counting frame. Click **Open for review** or **Retake**. New training and validation fields get automatic centers and measurements. Reserved test fields require manual centers. Confirm review and select **Save to library** before starting another field. A captured sample stays temporary until saved.
6. Choose **CSV** for the current measurements and capture details. Use **Back up** for the local library, including saved originals and calibration records. Repeat calibration when changing lenses for the first time or after changing the camera setup. The full analyzer has [live capture and batch export](STREAMLIT_GUIDE.md) too.

### Camera setup and troubleshooting

- Use the local address opened by the launcher. The browser must recognize the eyepiece as a video camera and supply 1920 × 1080. The preview starts only after **Start live**. The microphone stays off. **Stop camera**, closing the dialog and finishing a particle capture release the stream. **Freeze** alone keeps the camera ready to resume.
- If the browser shows your laptop camera, check the camera list. If the eyepiece is missing, close competing programs, reconnect USB, refresh the list and check site and system camera permissions. Try a current Chrome or Edge browser. Studio refuses frames at other resolutions. Avoid camera-side cropping or digital zoom.
- Select the actual physical objective every time. A scale captured live carries a camera identifier. The toolkit compares the reported device name and uses a browser identifier to distinguish identical names when both appear together. It cannot tell apart every pair of identical cameras, especially after a swap. Verify the optics and remeasure the slide when changing devices or adapters. Older reference scales and file-based calibrations may have no camera identifier.
- Each library has one active scale per lens and retains measured profiles in **Calibration history**. Estimates remain labeled until you capture that lens. Check a known distance before using results. A frozen slide or failed fit leaves the last saved scale intact. In the separate **Calibrate microscope** screen, **V-SCOPE Live** opens in slide mode only. Return to the main Studio for particles.
- The supplied V-SCOPE Measure 1.3 optics, geometry and drawing code is included in `studio/vscope`. This integration uses the browser’s camera interface for local capture on Windows and macOS. It does not launch the standalone Mac app, import that app’s saved settings, control a physical shutter or record movies. No additional camera package is installed.

## Calibrate from an existing photo

1. Click **Calibrate microscope**. Select **4×**, **10×**, **40×** or **100×** and click **Upload photo**. Choose an original image of the 1 mm / 100 stage micrometer taken at that objective. The fine interval is 0.01 mm, or 10 µm. Studio accepts one PNG, JPEG, WebP or TIFF image up to 12 MiB at a time.
2. Check the dots on the preview. Each dot should fall on the next fine tick. A successful fit saves immediately. Studio shows the measured scale, how many intervals it found and the width of the field. Repeat with a separate photo for each lens. Use **Back to Studio** to return to counting.
3. For particle photos, select the objective used at capture. Studio and the full batch analyzer read the same scales from the local library. Each measurement and CSV export identifies its scale and source. Use **Back up** to take the library and calibration photos with you.

**Camera setup.** Use original 1920 × 1080 Direct USB frames with the same camera, adapter, zoom, focus plane and sensor settings as the particle fields. Use full resolution and keep text and crosshairs away from the scale. Recheck after changing the optical path. An image’s dimensions alone cannot verify the camera, objective, cropping or digital zoom.

**Getting a good photo.** Focus on a row of fine ticks away from the central grid. Align it across the wide side. Show five or more complete tick marks at 4× or 10×, and at least three at 40× or 100×. More clear intervals improve the fit. Use the wide side especially at 100×, where only a few gaps may fit. Check the measurement against another span or another photo before reporting results.

**If Studio cannot find the scale.** The previous setting stays active. Retake the photo or click **Mark two ticks** in Studio. Zoom in, select two tick centers along the same ruler, enter the number of fine gaps between them and click **Save scale**. Two adjacent centers span one gap. Eleven consecutive tick centers span ten gaps. Place the endpoints along the ruler axis, perpendicular to the tick lines. The manual result depends on your clicks and interval count.

**History and earlier fields.** Each lens keeps its previous measurements. In **Calibration history**, choose **Restore** or **Use fallback**. Studio reopens saved fields with their recorded calibration. To remeasure earlier fields, select **Use latest scale**, review the marks and save a new revision. Unsaved drafts use the active scale. If the batch analyzer detects a different calibration on a saved field it asks before applying the change. Use one setup and objective per batch.

## Measure particles at 4×, 10×, 40× or 100×

1. Click **Add photo** and choose a clean, original 1920 × 1080 V-SCOPE Direct USB frame. Keep the camera, adapter, capture zoom and sensor settings the same as for the reference. Avoid overlays, resizing and cropping. The toolkit cannot identify the lens from the image dimensions.
2. In **Microscope objective**, select the lens used for that photo. Studio automatically finds and sizes shapes in a new training or validation field. Switching lenses recalculates lengths and areas for existing marks. Zooming the editor has no effect on sizes. Mark reserved test fields by hand.
3. Click a measurement row to see the yellow span. Add, remove or move a center to update the results. To repeat detection choose the appropriate contrast and click **Find particles**.
4. Check the frame, confirm review and save the revision. **CSV** exports the current marks, sizes, scale, objective and whether that scale is estimated. Export again after any changes.
5. Double-check the objective on each new draft, which can inherit the previous selection. Saved Studio revisions restore their own settings. Choose **No selection · Count only** for images from other setups, including FILT crops.


### Starting scales before new measurements

| Objective | µm per pixel | Pixels per 10 µm | Scale source |
|---|---:|---:|---|
| 4× | 0.454 | 22.03 | Stage micrometer |
| 10× | 0.1816 | 55.07 | Estimate from 4× |
| 40× | 0.0454 | 220.26 | Estimate from 4× |
| 100× | 0.01816 | 550.66 | Estimate from 4× |

**How the scales work.** The [included 4× slide](studio/reference-4x.webp) has 0.01 mm per fine interval. The toolkit measures about 22.04 px per gap after tilt correction. The initial 4× reference rounds to 0.454 µm/px. When you capture or upload the slide, the saved fit retains the unrounded value. Studio divides 10 µm by the measured spacing in pixels. In guided mode it divides the total distance in µm by the pixel span.

Lenses without a direct measurement use the active 4× scale multiplied by four and divided by the selected lens power. Replacing 4× updates only the 4× profile and those estimates. A lens with its own measured scale keeps it. The batch analyzer leaves concentration unavailable for estimates. The V-SCOPE application and its profiles remain unchanged.

**Checks.** Automatic detection requires multiple consistent, parallel tick measurements. The nominal pitch is used only as a check after measuring. A result outside ±25% of the expected pixel spacing for this setup is rejected. If a replacement differs from an existing measured pitch by more than 6%, verify the setup and use the two-tick method to confirm the larger change. These thresholds guard against selecting the wrong scale. They do not establish measurement uncertainty.

**Reading each row.** Span is the longest distance across the silhouette, also called maximum Feret diameter. Equivalent diameter is the diameter of a circle with that projected area. Both use µm. Projected area uses µm². Physical size is estimated from visible edges. Precision of the displayed numbers does not establish accuracy.

**Boundary checks.** Studio uses a global Otsu intensity cutoff. Automatic contrast treats the smaller intensity class as particles. Override it for dense fields. Side- or corner-touching pixels form one shape. Enclosed holes are filled. Auto detection keeps shapes of at least 8 pixels with centers inside the counting frame, excluding any that reach the outer image edge. In a nearly uniform field it may find none. A manual mark on a clipped shape, background, or a shape with two or more marks has a status and blank sizes. A single mark in a touching cluster may measure the entire cluster. Review any questionable outlines. For difficult images, the full analyzer provides additional threshold and separation options. The included 640 × 640 examples and FILT crops use other optics and are outside these presets.

## Start the app

**Windows**  Extract the whole ZIP and double-click **Start_Studio_Windows.cmd**. Leave the console open while you work. The launcher can use the full toolkit's existing Python environment. On a new computer install a 64-bit Python 3.12, 3.13 or 3.14 with the Windows py launcher. First setup uses the internet to install NumPy and Pillow. The browser opens a local address, normally http://127.0.0.1:8765/. If busy, the console shows the actual port. To stop the launcher, press Ctrl+C in its console.

**macOS**  Double-click **Start_Studio_macOS.command**. See [Mac setup](START_HERE_MAC.md).

**Manual launch on macOS or Linux**  In a terminal in this folder, with Python 3.12–3.14 installed, run

```sh
python3 -m venv .studio-env
. .studio-env/bin/activate
python -m pip install -r requirements-studio.txt
python studio_server.py
```

**Full analysis toolkit**  On Windows, **Run_Windows.cmd** starts the original Streamlit interface with Python 3.14 and more dependencies. Choose **Find particles using → Particle Studio detector** to apply the same saved weights in the calibrated analysis workflow. The original intensity, saturation and random forest options are still available. See [the Streamlit instructions](STREAMLIT_GUIDE.md) for those modes. The browser editor in Studio is the simplest place to curate labels.

## Review your first photo

1. Select **Train** and open **522.png**. Click **Compare predictions**. The supplied model marks 14 candidates while the published reference has 13 centers within the frame. This training photo illustrates a disagreement. It cannot establish accuracy.
2. Teal circles represent the current labels. Orange diamonds show a separate prediction layer. Check the extra orange diamond near the top of the frame. Zoom with the wheel, hold Space and drag to pan, and press H to inspect the unmarked image.
3. Click inside the frame to add a center. Click an existing mark to delete it or drag it to reposition it. **Undo** reverses mistakes. **Use predictions** replaces the working marks only after confirmation when existing marks are present. Compare before accepting anything.
4. Count a particle if its center falls inside the highlighted frame. Include its top and left edges and exclude its bottom and right edges. Leave a reviewed empty field at zero. Record uncertain cases in **Review notes**.
5. Check the review box and select **Save revision**. If a previous count was better, open **Revision history**, preview it and select **Restore centers**. Check and save again. The original image stays unchanged.
6. After a batch of corrections select **Retrain model → Start training**. Keep the window open until the results appear. Compare the new model with older versions in the detector menu. Newer is not automatically more accurate.

## Train on Brian's microscope images

Use **V-SCOPE Live** for new fields or **Add photo** for one existing PNG, JPEG or WebP at a time, up to 5 megapixels and 12 MiB. The app uses original pixel orientation. For larger count-only fields use documented native-resolution crops. Each built-in scale needs the complete original frame. Keep all crops, focal planes and repeat photos of the same slide/session together. Avoid overlapping fields when adding counts.

Choose one target name per particle definition and imaging setup. A useful first name is **Spirulina 10x** if that matches the food and objective. Keep the published Chlorella target for practice. Record the slide/session group and assign it before reviewing. Use different sessions for fitting, choosing settings and the final check. Do not rename near-identical crops to move them between sets.

| Split | Purpose | Minimum to enable training |
| --- | --- | --- |
| Training | Fits center locations and background | 3 photos with at least 20 total marked centers |
| Validation | Selects the detector variant, threshold and spacing | 2 photos with at least 5 total marked centers |
| Test | Checks a frozen model on independent slides | Not used by training. Saved test labels are locked. |

These are software minimums. For a useful pilot, try 30 training, 10 validation and 10 untouched test fields per target, spanning multiple independent sessions. Include blanks, debris, dim and bright fields, crowded clusters and sparse late-time samples. Have both partners count a subset independently and agree on what constitutes one particle before resolving differences. For clumps that cannot be resolved, define a countable unit before labeling.

Start with the radius in pixels of a typical particle at original resolution, about half its diameter. The included 640 × 640 examples use 8 px. The trained detector proposes centers. A separate calibrated measurement pass estimates the sizes of visible shapes. Neither step infers species or volume. Check precision, recall, count bias and absolute error on fresh slides across concentration levels before relying on trends. Keep a separate control for settling. Concentration also requires calibrated counted area and verified chamber depth or another known sampled volume.

## Storage and partner handoff

Open **Guide → Local storage** for the exact active folder. Both apps in this copy use the same folder.

- A fresh extraction uses the **Brian_Particle_Toolkit_Data/reference_library** folder under the current user's home. It reuses an existing 0.3 library without overwriting existing labels.
- A working copy containing **local_data/reference_library** uses that folder first. The PARTICLE_LIBRARY_DIR environment variable overrides either choice. Studio also accepts a --library path.
- **examples/** stores originals, PNG copies, annotation coordinates, source notes, split assignments and revision history. **studio_models/** contains each retrained neural network, the exact input annotations and validation results. The immutable starter is shipped under **models/studio/**.
- **Back up** exports the active saved library, including originals, notes, private labels, locally trained weights and calibration history. The calibrations folder stores the index and lossless PNG copies of decoded slide images. Keep your original camera files separately. Unsaved drafts stay out. Copy backups to separate storage. Only share a backup if its images and notes can be shared.
- To restore without overwriting anything, stop Studio and extract a trusted backup to a new folder outside the project. Point Studio at the resulting reference_library folder with --library. For both apps, set PARTICLE_LIBRARY_DIR to that folder before starting. Verify the counts and revisions before changing your primary copy.
- The distribution ZIP contains the source, public examples and starter weights. Different computers do not synchronize automatically. For two reviewers, keep a designated master copy and exchange a backup between review sessions. Do not overwrite concurrent edits with an older archive.

## Model and reproducibility

See [the model report](REPORT.md) for the held-out results and limits. To verify Studio in its Python environment, run

```sh
python -m unittest -v test_center_model test_studio_server test_sizing
```

After freezing a model trained on your own target, use **score_studio.py** for a final check. Run the first command to list model IDs and replace MODEL_ID in the second with the selected local model. On Windows use .studio-env\Scripts\python.exe or the Python executable from your active environment in place of python.

```sh
python score_studio.py
python score_studio.py --model MODEL_ID
```

The command saves one final_check.json per local model, excludes test groups used by earlier reports in this library and reprints an existing report without scoring it again. Refresh Studio to see the result. Do not tune a model against a previously viewed test set. The published five test photographs have already been used for the starter report.

Practice data and derived center annotations come from Pistolas et al., [CIDACC v1](https://zenodo.org/records/13219972), 2024, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The included provenance and model report describe the transformations. Retain these notices when sharing.
