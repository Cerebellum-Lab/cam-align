# cam-align

Standalone camera alignment and offset compensation app.

## What It Does

- Opens a single session or raw camera folder
- Identifies the master camera and the secondary camera
- Previews master, raw secondary, and compensated secondary frames side by side
- Supports dry-run compensation
- Runs a post-process check for paired side/front or left/right output
- Backs up files before in-place changes
- Supports explicit undo and failure recovery
- Detects compatible legacy ReachX scorer folders and can regenerate `hand.npy` and `pellet.npy` from camera scorer outputs

## Install And Run

Create or activate the shared conda environment:

```powershell
conda create -n reachxtools python=3.10
conda activate reachxtools
```

Install dependencies and run the GUI from the repo:

```powershell
cd cam-align
python -m pip install -r requirements.txt
python run_app.py
```

Or install the package locally and use the console script:

```powershell
conda activate reachxtools
cd cam-align
python -m pip install -e .
cam-align
```

## Requirements

- Python 3.10 or newer
- PySide6
- NumPy
- pandas
- OpenCV
- tables
- PyYAML
- SciPy

## Notes

- The tool is self-contained and does not import `reachx`.
- It is intended to be portable. Copy the folder elsewhere and run it in its own environment.
- Compensation keeps the master timeline authoritative and applies offsets only to selected secondary cameras.
- `systemdata_copy.yaml` is used to choose the master camera.
- `cam3` and `stimCam` are ignored by the compensation flow.
- Legacy scorer folders with `sideCam.npy` and `frontCam.npy` can regenerate `hand.npy` and `pellet.npy`; fixed-cam scorer trajectory regeneration is not implemented.
- Timestamp files are inspected for dropped frames. If drops are detected, the app warns the user because it does not correct mid-recording hardware drops.
- The `Post-Process Check` button uses `ffprobe` and OpenCV frame reads to verify videos and paired artifacts after compensation.
- `ffmpeg` and `ffprobe` are not installed by `pip` and are optional. The app looks for them on `PATH` and in the WinGet FFmpeg package folders; `File > Set ffprobe Path...` points it at an `ffprobe` elsewhere. Without `ffprobe` the post-process check skips its ffprobe steps and reports that. Without `ffmpeg`, compensated `.mp4` videos are written with OpenCV's writer instead of `ffmpeg`.
- If the master/secondary frame count mismatch exceeds 10000 frames, the tool warns of a significant acquisition error and continues only if you confirm.
- A length difference is not an offset. If one camera only stopped recording earlier, the videos already match near offset 0 and only the tail is normalized. Check the offset in the preview at several points before running.

## Typical Workflow

1. Open a session folder in the app.
2. Confirm the master camera selection.
3. Preview the raw and compensated secondary videos.
4. Run a dry pass if you want to inspect the offset before writing files.
5. Apply compensation after the backup is created.
6. Regenerate compatible scorer outputs if the selected session has a supported legacy scorer folder.
7. Run the post-process check to verify the output.
