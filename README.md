# comfy-worker

An image of [runpod-workers/worker-comfyui](https://github.com/runpod-workers/worker-comfyui) (AGPL-3.0) with a newer ComfyUI than its own releases have.
Nothing of it is kept here: the workflow in `.github/workflows` takes its source at a tag, adds the folder `background_removal` to the model paths, and builds
the `base` target with the ComfyUI version given. No models are in the image.

`ghcr.io/meturgut/comfy-worker:<worker version>-comfyui-<ComfyUI version>`
