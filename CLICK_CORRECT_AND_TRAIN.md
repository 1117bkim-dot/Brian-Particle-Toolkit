# Click, correct, save, train

This guide is for version 0.3.0. Stop the old app, extract the complete new ZIP,
and run Run_Windows.cmd. The launcher installs the added training dependency.

## Correct a photograph

1. Upload a microscope photo or select an included practice photo.
2. Use **Unselect all** if the automatic count is poor.
3. Click the center of each correct particle. An existing detection becomes
   selected; a missed particle gets an orange center marker. The count updates.
4. Click a selected mark again to remove it. Use **Undo click** to reverse a click.
   **Select all** restores all automatic detections; it leaves clicked additions.
   **Unselect all** clears automatic selections, clicked additions and the legacy
   number-only manual count.
5. Use **Zoom 2× / 4×** and the image scrollbars for crowded fields. Zoom changes
   the display only: all saved positions remain original-image pixel coordinates.
6. If one outline contains two cells, unselect that outline, choose **Add missed
   particle**, and click both centers. Add mode bypasses rejected detections, but
   will not add another point over a currently selected detection.
7. Count only centers inside the blue frame. **Hide marks** helps inspect the photo.
8. Check **I checked the frame and all detections against the original image**.
   A subsequent click or table edit clears that confirmation automatically.

Each click records a center. A separate step measures visible outlines
when calibrated. Shared or missing boundaries leave physical sizes blank. The numeric manual-count
field still works for results, but such counts cannot enter the training library
until all missing centers have been marked and the numeric field is zero.

## Save a corrected example

Expand **Save corrected example to the reference library**.

- **Target particle / food name:** use one consistent name for the food or particle
  definition. Different targets train separate models. Do not call all debris food.
- **Slide / acquisition session group:** all photos, crops and focus planes from
  the same slide/session use the SAME group. Different photos from one slide are
  not independent experiments.
- **Use this example for:** Training, Validation (choose settings), or Test (reserved).
  A photo's split is locked after saving. Pick groups before labeling; keep a group
  in one split. Training refuses cross-split groups and duplicate image identities.
- Click **Save corrected example**. The original photo, a lossless PNG copy,
  corrected total, all positive center coordinates, rejected candidate positions,
  notes, source, settings and hashes are saved. An empty reviewed image is valid
  negative material. Later corrections replace the current annotation while
  retaining previous versions in the photo's history folder.

To resume an example, choose **Open a saved reference-library photo** (or upload
the same photo), match its frame inset, and click
**Load saved particle marks**. This restores saved centers as manual marks, so it
also works when a different detector produced the current automatic candidates.
It clears the current selections and requires another review before saving.
Changing detection settings creates a new session review; save useful corrections
before changing settings or closing the browser.

The default data folder is **Brian_Particle_Toolkit_Data/reference_library** inside
your Windows or Mac home folder. The app displays the exact path. It persists
across restarts and toolkit updates on that computer. **Back up reference library**
downloads the photos, labels, histories and locally trained models. Keep that ZIP.
On a different computer, extract its reference_library folder inside
Brian_Particle_Toolkit_Data in that computer's home folder while the app is stopped.
Do not overwrite a different existing library without preserving a backup.
Advanced users may set PARTICLE_LIBRARY_DIR before launching the toolkit.

## Proper starter materials

Click **Add published labeled samples to library** to add 30 CIDACC Chlorella
photographs: 20 training, 5 validation and 5 reserved test images. They contain
61, 46 and 21 marked centers inside the 10% inset frame, respectively.
These reference centers are derived from the dataset's published manually annotated
bounding boxes. They are NOT taken from the toolkit's automatic predictions or
from AI-generated photos. Bounding-box centers are a point-label approximation;
they are not traced masks or proof of species identification by this toolkit.

Source: Pistolas, Kyratzopoulou, Malletzidou, Nerantzis, Kiourt and Kazakis (2024),
CIDACC v1, https://zenodo.org/records/13219972, CC BY 4.0.
The source archive's published MD5 was verified. Photo bytes are preserved; derived
annotations retain attribution. Whole-photo split assignments follow the earlier
frozen manifest. Photos from the same laboratory do not establish independent-day
or independent-camera performance. All source and split details are in each
annotation's provenance. Importing again skips existing examples and preserves edits.

These are practice materials. Brian's actual food, camera, grid, lighting and
particle size will need their OWN correctly labeled material. Avoid mixing unrelated
sources merely to increase the image count. No NOAA monitoring table or illustration
is treated as image-training ground truth.

## Train a candidate model

1. Under **Reference library and training**, choose the target.
2. Enter an approximate particle radius in **original-image pixels**, not micrometers
   or display pixels. Use consistent optics and scale for that target. This radius
   controls training background guards, candidate spacing and validation matching;
   it is not a measured cell size.
3. Click **Train new reference model**. The app uses only training photos to fit a
   small random forest. Small disks around labeled centers supply positive samples;
   clear areas well away from marked particles supply background samples. Uncertain
   rims and everything outside the counting frame are ignored.
4. Validation photos select threshold and minimum peak spacing by one-to-one
   center matching, with count error as a tie breaker. The matching tolerance is
   the radius specified before training. TEST PHOTOS ARE NOT READ during training.
5. A separate timestamped candidate model is saved. The supplied Chlorella model
   is preserved. Choose **My reference-library detector (experimental)** under
   **Find particles using**, then select the saved model.
6. Review new predictions and correct additional TRAINING examples. Validation
   scores are tuning scores, not an unbiased final test result. The app deliberately
   does not show a new-model independent test score. Have the mentor plan a separate
   final blinded test before claiming accuracy on experiments.

Minimum software requirements: 3 training images with 20 total marked particles,
2 validation images with 5 total marked particles, and no shared slide/session
between splits. These small minimums let the workflow run; they do not establish
adequate training or reliability. A practical initial data collection target is
60–100 representative camera images from multiple slides and days, with blanks,
debris, bubbles, faint targets and varied concentrations. This is a proposed pilot,
not a guarantee of sufficient data.

The point learner is experimental, does not identify species or prove an object
is edible, and can make substantial mistakes. It estimates centers, not cell
outlines or physical size. Changing the microscope scale may require a new model.
Saving a former test photo as training data excludes it as an independent test for
that new model; the annotation records the photo's historical split. Previously
reported test scores describe the old model, not an updated model trained on them.

## Export contents

The regular results ZIP now includes **particle_centers.csv** and
**reviewed_points.json**, alongside field summaries, automatic-object measurements,
settings and annotated PNGs. These contain selected automatic centers and manually
clicked centers. The reference-library backup additionally contains the original
photos and versioned labels needed to train again. Numeric-only manual additions
are explicitly marked as unlocated and are not training labels.
