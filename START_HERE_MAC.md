# Particle Studio 0.8.0 on Mac

1. Extract the entire ZIP into a new writable folder. Keep your previous copy and library. Install 64-bit Python 3.12, 3.13 or 3.14 if needed.
2. Double-click **Start_Studio_macOS.command**. The first launch sets up NumPy and Pillow in the toolkit’s own `.studio-env` folder. Allow internet access for that first install. No administrator privileges are needed.
3. Leave Terminal open. If the browser does not open, paste the exact local address shown in Terminal into Safari or Chrome. Check the library path printed below it.
4. Plug in the USB eyepiece and close standalone V-SCOPE and other camera apps. In Studio select **V-SCOPE Live → Start live**. Allow camera access in the browser and macOS. Select **PC Camera** or the microscope and verify the preview. If you cannot see the camera, check permissions and try Chrome at the local address.
5. Select the physical lens, choose **Micrometer** and focus the slide. Click **Use for calibration**. Check the marks on consecutive fine ticks. Studio saves each successful fit automatically. Repeat for each lens and after a change of optics.
6. Replace the slide with the sample at the same objective and choose **Switch to particles**. For an already calibrated lens, start in **Particles**. Verify the objective and choose **Use for counting**. Enter the target and slide or session, then click **Open for review**.
7. Check all marked centers in the counting frame. Click to add or remove a center, or drag it to reposition it. Test photos require manual marks. Confirm review and click **Save to library** before capturing another field. **Save revision** keeps later edits.
8. Click **CSV** to export sizes and flags. Choose **Back up** to download the saved library. When finished, press **Control-C** in Terminal.

For existing files choose **Calibrate microscope → Upload photo** for the slide or **Add photo** for a sample. See [Camera setup and troubleshooting](README.md#camera-setup-and-troubleshooting) for more details.

## Use the microscope scale

V-SCOPE Live captures a clean camera frame. The rulers, scale bar, grid and preview zoom affect only what you see. For file imports, use an original field without text or overlays.

Use the 1 mm / 100 slide with 10 µm per fine gap. Keep the Direct USB camera at the same original 1920 × 1080 capture settings. Show at least five complete fine marks at 4× or 10×, and three at 40× or 100×. If only two are visible, use **Mark two ticks**, enter the number of gaps and choose **Save scale**.

The original 4× reference and estimates remain available until you provide slide measurements. Use **Calibration history** to restore a previous scale. Reopening an existing particle field keeps its saved scale unless you choose **Use latest scale**. Keep unrelated images, including FILT crops, in **Count only** mode.

## If setup stops

Check that the entire folder was extracted and a supported Python is installed. If a wheel is unavailable, check the connection and Python version, then retry. For an incompatible environment, extract a fresh copy alongside the old one. Stop if macOS warns that a file is unsafe.

Studio reuses `~/Brian_Particle_Toolkit_Data/reference_library` by default. An existing `local_data/reference_library` in the toolkit takes priority. An explicit `PARTICLE_LIBRARY_DIR` overrides both. Check **Guide** before saving if you expected a different library.
