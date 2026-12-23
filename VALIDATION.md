# Validation status · Particle Studio 0.8.0

## Direct microscope capture

Chromium on Linux received simulated 1920 × 1080 camera feeds. One replayed the supplied 4× slide as video. The measured spacing was about 22.036 px per 10 µm, or 0.45381 µm/px. A separate field of eight synthetic particles produced eight centers at the expected coordinates. With preview rulers, grid, scale bar and 4× view zoom enabled, the captured PNG matched the decoded video frame pixel for pixel. Small differences from a source photo can arise during video conversion.

Tests covered choosing the USB camera, switching devices, permission denial and retry, delayed access after closing the dialog, disconnect and reconnect, recovery of a frozen frame, calibration, guided remeasurement, wrong-lens rejection, retaking a field, saving and exporting. A simulated 10× slide and a known rectangle exercised the full Streamlit capture and results ZIP workflow. Device mismatch and profile changes were checked against temporary libraries.

These checks establish software behavior with known inputs. They do not validate the manufacturer’s USB driver, native macOS or Windows operation, the physical camera or real sample accuracy. Before collecting experimental data, check the live picture, verify consecutive tick marks on each objective and test the saved scale against another known span. The 10×, 40× and 100× values remain estimates until measured on your microscope.

## Earlier checks for version 0.7.0

## Saved micrometer calibrations

The actual supplied 4× photo produced 30 consecutive detected ticks spanning 29 fine intervals. The fitted pitch was approximately 22.037 pixels per 10 µm, giving 0.45378 µm/px. This agrees with the included rounded 0.454 µm/px reference. The other lenses were tested with generated patterns at known spacings. The release contains no new physical measurements at 10×, 40× or 100×. Check those lenses directly with a slide on Brian’s microscope before using the results.

The Python 3.12 suite passed 66 tests and 8 subtests on Linux. Checks included tilted, inverted and softly focused slide patterns, insufficient tick support, blank frames, conflicting scales, wrong objective, damaged index, stale edits, a two-tick measurement, storage and reopen, backup recovery, preservation of earlier field measurements, batch analysis and exports. Streamlit AppTest exercised a real 4× upload and a generated 10× slide.

Chromium tests used temporary local libraries. They covered all four uploads, the preview markers, guided calibration with a two-tick TIFF, rejected images, restoring a previous profile, returning to an estimate, reloading, mobile layout, the main review screen, recalculating an existing annotation and CSV metadata. Native Windows and macOS launch behavior and the higher objectives on the physical microscope were not tested here.

Automatic detection looks for regular, consecutive strokes across parallel sections and corrects for the measured tilt. The fit is computed independently of the nominal magnification. A plausible-looking pattern can still be the wrong reference. Check that the detected centers fall on consecutive fine ticks and compare with a separate known length. The two-tick option relies on the user to identify the correct marks and gap count. The scale does not establish optical resolution or the validity of particle segmentation.

## Prior checks for version 0.6.0

## Objective scales and particle sizing

Only the 4× setting has a physical reference. A direct check of the supplied 0.01 mm micrometer image gives about 22.03 pixels per interval after tilt correction. The stored 4× scale is 0.454 µm/px. The three calculated scales match the lens-ratio calculation in the supplied V-SCOPE Measure 1.3 optics code for a fixed camera, optical path and 1920 × 1080 frame.

These are software checks on a synthetic rectangle 40 pixels wide and 30 pixels tall. Its maximum span is 50 pixels and its projected area is 1,200 square pixels.

| Objective | Source | Span (µm) | Area (µm²) |
|---|---|---:|---:|
| 4× | Measured scale | 22.7 | 247.3392 |
| 10× | Estimate from 4× | 9.08 | 39.574272 |
| 40× | Estimate from 4× | 2.27 | 2.473392 |
| 100× | Estimate from 4× | 0.908 | 0.39574272 |

The Python suite passed 46 tests on Linux with Python 3.12. Tests cover the slide pitch, maximum Feret geometry, area and equivalent diameter, bright and dark particles, clipped or shared outlines, calibration changes, saved revisions, incompatible dimensions and count-only mode. Streamlit AppTest also checked exported metadata and the concentration guard for estimated scales.

Chromium checks exercised the local Studio with 12 synthetic shapes across all four objectives. All 48 exported rows retained the original centers and used the selected linear and squared scale factors. Checks included changing objectives quickly, correcting centers, saving, reopening and comparing micrometer spans. Native Windows and Mac launches were not tested here.

The calculations assume the nominal lens powers. They do not validate the other three lenses on the microscope. Verify those settings on the actual slide before reporting sizes. Test boundary accuracy separately on representative fields.

## Version 0.3.0: image clicking, reference library, point training

- Python 3.14.10 automated suite: **21 passed**. Tests cover original counting
  behavior plus click-data validation, saved correct counts, annotation history,
  split locking, duplicate identity, group leakage rejection, library backups,
  published references, model export/inference and one-to-one point matching.
- A reserved test image was deliberately removed in a training test. Training
  completed because reserved test pixels are never opened. Model selection uses
  validation only; no new-model test accuracy is claimed.
- Chromium browser testing confirmed clicking to remove/reselect detections,
  clearing all selections, adding missed centers, undoing, zoom-coordinate mapping,
  saving, restarting and restoring saved marks, and review invalidation after a click.
  Result-export count and center coordinates matched the UI. No JavaScript errors
  occurred in the successful click/save/reload/training checks.
- The library import supplied exactly 20 training, 5 validation and 5 test photos,
  with 61, 46 and 21 reference centers respectively. A second import added nothing
  and did not overwrite corrected examples. References derive from published manual
  bounding boxes, not predictions. Source license and provenance are preserved.
- Both the training function and the app's training button completed on the starter
  materials. A standalone run took about 16.83 seconds here. This is not a Windows
  speed promise. It obtained validation precision 0.795, recall 0.674 and count MAE
  1.40 at the selected 8-pixel matching tolerance. These small-set TUNING scores are
  not an independent test or comparable to the original model's box-IoU test scores.
- Chromium also verified selecting the trained reference model, clearing its count,
  adding a clicked center, opening a library photo and restoring its saved marks.
  Streamlit AppTest loaded the newly trained point model without exceptions. Its
  output on the synthetic image was 21 candidates, not the true count of 12; that
  image is outside its Chlorella training material and demonstrates continued need
  for review. No claim of universal food detection is made.
- A CPython 3.14 standard Windows x64 scikit-learn 1.8.0 wheel was verified on PyPI.
  Native Windows/Mac launchers and microscope USB drivers were not exercised here.
  Runtime dependencies are pinned; JavaScript uses native Streamlit components v2
  with no external script service or extra image-click package.

## Version 0.2.0: learned pilot and manual selection controls

- Test suite on Python 3.14.10: **14 passed**, including Unselect all, Select all,
  clearing manual additions, review invalidation and trained-mode input checks.
- Streamlit AppTest loaded the trained model on held-out image 257, produced six
  candidates, cleared the count to zero with Unselect all, and restored six with
  Select all without exceptions. Six is the observed model output, not a claim
  that it is the image's true count.
- The custom NPZ inference implementation matched scikit-learn's full probability
  map on a validation image with a maximum difference of zero. It took about
  8.44 seconds in this CPU environment; Windows timing is unmeasured.
- Training used 324 photographs, validation used 70 and final testing used 70.
  Exact decoded-image duplicates were checked before splitting; none were found.
- Final test count error was 1.20 particles/image; strict box-matching precision
  was 65.6% and recall was 51.4%. See models/EVALUATION_REPORT.md for all baselines,
  matching definitions, counts and scientific limitations. These results do not
  establish accuracy on Brian's camera, actual food, cell sizes or concentration.
- Run_Windows.cmd now suppresses the first-use email prompt and explicitly uses
  port 8501. Stop an older app before starting this version. The Windows command
  launcher itself has not been run on Windows here.
- All source files compile. The runtime needs no additional package beyond the
  prior Python 3.14 release; scikit-learn is needed only to reproduce training.

## Version 0.1.1: Python 3.14 compatibility update

- Updated pandas from 2.2.3 to 2.3.3, which supports Python 3.14:
  https://pandas.pydata.org/docs/whatsnew/v2.3.3.html
- Installed the toolkit requirements in a clean Python **3.14.10** environment.
- Re-ran the test suite: **12 passed**.
- Streamlit AppTest opened the app, displayed 12 synthetic particles and exposed
  the results download without exceptions.
- A pip dependency-resolution dry run for standard CPython 3.14 / Windows x64
  found binary wheels for the requirements and their resolved dependencies.
- Added Run_Windows.cmd, which selects Python 3.14, uses its own containing
  directory, creates .venv314, installs requirements and launches the app locally.
- Runtime tests were performed on Linux. The Windows command launcher itself
  has not been executed on Windows in this environment.
- The counting algorithm and its biological accuracy limits are unchanged.

## Original version 0.1.0 validation record

Executed December 5, 2026 in Python 3.12 on Linux.

## Software checks

- `python -m pytest -q`: **12 passed**. Covers separate-object counts, touching
  object separation, blank images, neutral-grid color separation, calibration,
  counting-frame boundaries, clipped objects, dilution and volume calculations.
- Streamlit AppTest: starts without exceptions, displays 12 synthetic candidates,
  exposes the results export, resets review after detection settings change,
  keeps concentration disabled for practice images, and opens a real CIDACC image
  using the color detection option without exceptions.
- Source files compile successfully.

A dependency emitted a pytest deprecation warning; no test failures resulted.
The UI was tested programmatically, not with a physical Mac/Windows installation
or USB camera. No research-data accuracy claim follows from these software tests.

## Real-image pilot: useful failure cases

Three unmodified published CIDACC images were included with original bounding-box
annotations. The table compares published annotation centers inside the 10%-inset
counting frame with the prototype's candidates. Settings: color saturation,
manual threshold 0.200, equivalent diameter 6–70 pixels, no background correction,
no watershed. The threshold was explored on these practice images; this is an
illustrative pilot, not an independent held-out performance study.

| Image | Published objects with centers in frame | Prototype candidates |
|---|---:|---:|
| image_1.png | 1 | 1 |
| image_10.png | 3 | 3 |
| image_101.png | 3 | 1 |

The detected centroids fell within published boxes in this small check. The method
missed two annotated objects in image_101. Default automatic thresholds also picked
up background/grid artifacts; therefore their candidate totals must not be treated
as true counts. Color segmentation can omit pale cell regions and underestimate
full cell area. No concentration or physical-size validation was possible from
these practice images.

## Before experimental use

Take stage micrometer images for each additional objective and check the camera settings. Collect chamber images, blank samples and actual food images. Document a full-depth counting protocol. Evaluate manually labeled images across the intended density range, establish repeatability between fresh chamber loads and check dilution proportionality. Select settings on a pilot set, then evaluate separate representative images. Use matched animal-free controls when interpreting changes in the feeding experiment.
