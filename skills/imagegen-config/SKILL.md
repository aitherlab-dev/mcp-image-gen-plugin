---
name: imagegen-config
description: Interactive configuration for mcp-image-gen. Use when the user wants to configure image generation settings, manage models, download new models, set default dimensions, configure LoRA adapters, or change storage paths. Triggers on /imagegen command.
---

# Image Generation Configuration

You are helping the user configure their local image generation MCP server (mcp-image-gen).

## Step 1: Read current configuration

Call the `get_settings` MCP tool (from the mcp-image-gen server) to get the current configuration. Present it to the user in a clear, readable format:

- **Active model** and its settings
- **Default dimensions** (width x height)
- **Default steps**
- **Storage paths** (models, images)
- **Available models** with their key parameters (steps, dimensions, LoRA, optimization flags)

## Step 2: Ask what to change

Ask the user what they want to configure. Common tasks:

### Change active model
Call `update_settings` with `selected_model` set to the desired model ID.

### Download a new model
Call `download_model` with the model ID. If the model isn't in models.json yet, first call `add_model` with the HuggingFace repo details, then `download_model`.

### Change default dimensions or steps
Call `update_settings` with `width`, `height`, and/or `steps`.

### Configure a model's optimization
Call `update_model` with the model ID and the settings to change:
- `offload_cpu` — offload to CPU to save VRAM (slower but uses less GPU memory)
- `flash_attn` — enable flash attention (faster inference)
- `vae_tiling` — enable VAE tiling (uses less memory for large images)

### Configure LoRA
Call `update_model` with:
- `lora` — absolute path to a `.safetensors` LoRA file
- `lora_strength` — multiplier from 0.0 to 2.0 (default 1.0)
- `lora_enabled` — true/false to toggle without removing the path

### Change storage paths
Call `update_settings` with `models_path` and/or `images_path`.

### Add a custom model
Call `add_model` with at minimum:
- `id` — unique identifier (kebab-case)
- `name` — human-readable name
- `diffusion_repo` — HuggingFace repo (e.g., "org/model-name")
- `diffusion_file` — model filename in the repo (e.g., "model-Q8_0.gguf")

Optional components: `vae_repo`/`vae_file`, `llm_repo`/`llm_file` (for FLUX text encoder), `clip_l_repo`/`clip_l_file`, `t5xxl_repo`/`t5xxl_file`.

### Remove a model
Call `remove_model` with the model ID. Note: this only removes the entry from config, downloaded files stay on disk.

## Guidelines

- Always show current state before making changes
- Confirm changes with the user before applying
- After applying changes, read config again to verify
- Keep explanations simple — the user is not a programmer
- Speak Russian
