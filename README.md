# 🖤 FLUX.1 Krea [dev] Workflow: 3 LoRA Slots + Reference Image

A text-to-image ComfyUI workflow for FLUX.1 Krea [dev]. It includes three optional LoRA slots, a reference-image path, and a 1.5x detail upscale pass. Both optional groups start bypassed, so a first run is plain text-to-image. No custom nodes are required.

by BloodRaiNxp

Also on Civitai: [Krea_xp on Civitai](https://civitai.com/models/3074444)

![Workflow overview](images/download%20%281%29.png)

![Example output](images/download.png)

## Requirements

Use a recent ComfyUI (this graph was built against 0.47.0 node definitions). Every node is a core ComfyUI node. No third-party custom node packs are required. If nodes appear red or missing, update ComfyUI.

Drag `Krea_xp.json` onto the ComfyUI canvas, or use **Load**.

### Models

Download the files below and put them in the usual ComfyUI model folders, then confirm the names in the loader dropdowns.

Portable Windows install (default path): `ComfyUI_windows_portable\ComfyUI\models\...`

Regular / other installs: `ComfyUI\models\...`

| Role | Filename (as set in the workflow) | Folder | Download |
| --- | --- | --- | --- |
| Diffusion model (default, lighter, 12–16 GB VRAM) | `flux1-krea-dev_fp8_scaled.safetensors` | `models/diffusion_models` | [Comfy-Org/FLUX.1-Krea-dev_ComfyUI](https://huggingface.co/Comfy-Org/FLUX.1-Krea-dev_ComfyUI/resolve/main/split_files/diffusion_models/flux1-krea-dev_fp8_scaled.safetensors) |
| Diffusion model (original, larger, gated) | `flux1-krea-dev.safetensors` | `models/diffusion_models` | [black-forest-labs/FLUX.1-Krea-dev](https://huggingface.co/black-forest-labs/FLUX.1-Krea-dev) |
| Text encoder | `clip_l.safetensors` | `models/text_encoders` | [comfyanonymous/flux_text_encoders](https://huggingface.co/comfyanonymous/flux_text_encoders/resolve/main/clip_l.safetensors) |
| Text encoder | `t5xxl_fp8_e4m3fn.safetensors` | `models/text_encoders` | [comfyanonymous/flux_text_encoders](https://huggingface.co/comfyanonymous/flux_text_encoders/resolve/main/t5xxl_fp8_e4m3fn.safetensors) |
| VAE | `ae.safetensors` | `models/vae` | [Comfy-Org/Lumina_Image_2.0_Repackaged](https://huggingface.co/Comfy-Org/Lumina_Image_2.0_Repackaged/resolve/main/split_files/vae/ae.safetensors) |
| LoRA (optional) | `your_lora.safetensors` (placeholder) | `models/loras` | pick your own |

If you use the original `flux1-krea-dev.safetensors` and VRAM is tight, set `weight_dtype` to `fp8_e4m3fn` on the UNET loader.

In **Load CLIP (type flux)**, the type must be `flux`.

The three LoRA slots are pre-filled with the placeholder name `your_lora.safetensors` and all three start bypassed (purple) at strength `1.0`. To use a LoRA: pick the file, click the slot, and press **Ctrl+B** to turn it on. Only un-bypass a slot after a real LoRA file is selected. Most Flux Dev LoRAs work with Krea too. If a LoRA has a trigger word, add that word to the prompt.

**FLUX.1 Krea [dev]** is a Black Forest Labs model and is released under a [non-commercial licence](https://huggingface.co/black-forest-labs/FLUX.1-Krea-dev). Read it before any commercial use. That licence applies to the model weights, not to this workflow.

## How to load

1. Open ComfyUI.
2. Drag `Krea_xp.json` onto the canvas, or use **Load**.
3. Confirm the Krea model, CLIP, and VAE in the loader nodes.
4. A sample prompt is already in the Positive Prompt box. Edit it or replace it.
5. Queue Prompt (Ctrl+Enter).

## Key settings

These defaults are already set in the graph:

| Setting | Value |
| --- | --- |
| Steps | 28 |
| CFG | 1.0 (Flux uses the Flux Guidance node instead) |
| Sampler | euler |
| Scheduler | simple (beta also works) |
| Flux Guidance | 3.0 (try 2.5–4.5) |
| Size | 1024 × 1024 |
| LoRA slots | all three start bypassed, strength 1.0 |
| Negative prompt | none (Zero Out node) |
| Seed | randomize |
| Filename prefix | `Krea_xp` |

Flux Guidance: lower (around 2.5–3.0) is softer and helps avoid halos and harsh edges. Higher follows the prompt more closely.

Change size only on the **Width** and **Height** nodes. There is an aspect-ratio cheat sheet in the Size group. Keep both numbers a multiple of 16. For larger pictures, use the 1.5x upscale group instead of a huge latent size.

### Bypass vs mute

- Bypass a node with **Ctrl+B** (it turns purple; the signal still passes through).
- Do not use **Ctrl+M** (mute, grey). Muting breaks the chain and gives a "Missing connection" error.
- For a group, right-click the group title and choose **Set Group Nodes to Always** (on) or **Bypass Group Nodes** (off). Never choose **Set Group Nodes to Never** (that is mute).

### Reference Image group (starts bypassed)

Image-to-image. Right-click the group title and choose **Set Group Nodes to Always**. Load your picture in **Reference Image**, then set the main KSampler denoise to `0.50`–`0.75` (`0.50` stays closer to your picture, `0.75` repaints more). The picture is cropped to Width × Height. Leave the blend at `0.00`.

To turn it off: right-click the group title, choose **Bypass Group Nodes**, and set denoise back to `1.00`.

### Upscale 1.5x group (starts bypassed)

No extra upscale model is required. Right-click the group title and choose **Set Group Nodes to Always**. A 1024 px image becomes 1536 px, then a light second pass (denoise `0.45`) redraws the enlarged picture. Try `0.30` to stay closer, or `0.55` to change more. Out of VRAM? Set the scale to `1.25`.

To turn it off: right-click the group title and choose **Bypass Group Nodes**.

## Troubleshooting

- "Missing connection" / a red node after Ctrl+M: you muted a node. Select it, press Ctrl+M again, and use Ctrl+B instead.
- Halos or harsh edges: lower Flux Guidance to 2.5–3.0.
- Out of memory: use the fp8_scaled Krea model, a smaller Width/Height, or set the upscale `scale_by` to 1.25.

## Files

- `Krea_xp.json` — the workflow
- `LICENSE` — CC BY 4.0 license

## License

This workflow is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You're free to use, and share, including commercially, as long as you credit **BloodRaiNxp** ([@BloodRaiNxp on X](https://x.com/BloodRaiNxp)).

FLUX.1 Krea [dev] itself is a Black Forest Labs model with a [separate non-commercial licence](https://huggingface.co/black-forest-labs/FLUX.1-Krea-dev).
