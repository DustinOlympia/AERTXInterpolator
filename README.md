# RTX Slow Motion for After Effects

**Smooth slow motion using the RTX interpolator node in ComfyUI, run straight from After Effects.**

AE Extended sends your clip to your local ComfyUI, generates the in-between frames on your RTX GPU and imports the result back into your project.

- **RTX frame interpolation:** set your multiplier and go.
- **Slow motion output:** the new clip plays at your original frame rate.
- **Runs locally:** no cloud API.
- **No need to build node graphs:** the workflow is already set up.

## How to use it
1. Select a video footage layer (not a precomp) and set the work area.
2. Set the multiplier.
3. Press **Run: Send, Interpolate, Import**.

## Get it
1. Download [Download-AE-Extended.bat](https://github.com/DustinOlympia/rotobrushsam3/raw/main/Download-AE-Extended.bat) and run it. The full package is 16.9 GB.
2. Right-click `Install.bat` and choose **Run as administrator**.
3. Run `C:\AEExtended\ComfyUI_windows_portable\run_nvidia_gpu.bat` and keep that window open.

**Requires:** Windows, After Effects and an NVIDIA RTX GPU.

## More from me
[Dustinolympia on Hugging Face](https://huggingface.co/Dustinolympia)
