# Agent Asset Forge

**Local-first AI image asset generation for coding agents.** Use a running ComfyUI installation to create 2D game/web assets, save them with metadata, import licensed assets, package a reusable library and expose tools to AI agents through MCP.

[Turkce kurulum rehberi](docs/README.tr.md) · [NEO Windows devam rehberi](docs/NEO-NEXT-STEPS.tr.md)

> v0.1.0 starter kit. The 10 offline unit tests passed. A real 512×512 SD1.5 image was generated successfully on a Windows NVIDIA RTX 3080 Ti PC using ComfyUI 0.46.0 and Asset Forge. SDXL, CUDA 13, video and 3D workflows have **not** been validated on that PC.

## Features

- Generate images using ComfyUI's API and a classic KSampler checkpoint workflow
- Batch-generate from JSON manifests
- Import local assets with provenance and manually declared licenses
- Catalog files with JSON metadata, including model, prompt, seed and license
- Export tracked assets to ZIP without accidentally including unrelated files or API keys
- Optional MCP server: generate_image, list_assets, import_local_asset

This release does NOT automatically create 3D models, videos, spritesheets, playable games or download licensed Fab/Quixel marketplace assets. Additional models and integrations are necessary for those workflows.

## Requirements

Python 3.10+, ComfyUI at http://127.0.0.1:8188 (or configured address), a compatible installed checkpoint, and sufficient compute. The source code does not require paid subscriptions.

## Install

    git clone https://github.com/Mert-Oezdemir/agent-asset-forge.git
    cd agent-asset-forge
    python -m venv .venv
    # macOS/Linux: source .venv/bin/activate
    # Windows PowerShell: .venv\Scripts\Activate.ps1
    python -m pip install -e .
    assetforge --help

Run ComfyUI separately, then inspect available checkpoint filenames:

    assetforge doctor

Replace the placeholder model filename below with a real checkpoint reported by the doctor command.

## Generate images

    assetforge generate "cinematic moonlit forest with fog" --name forest-bg --checkpoint "YOUR_INSTALLED_CHECKPOINT.safetensors" --kind background --width 768 --height 768 --output assets

Offline workflow preview (does NOT generate an image):

    assetforge generate "glowing fantasy sword" --name sword --checkpoint example.ckpt --dry-run

Batch generation:

    assetforge batch examples/manifest.json --output assets

For the batch manifest, first replace placeholder model names with an installed checkpoint. To generate a new manifest:

    assetforge init --path my-assets.json

## Import existing licensed assets

    assetforge import ./downloaded/sword.png --name sword --license CC0-1.0 --source-url https://example.org/source --output assets

The license is user-declared, **not automatically verified**. Check source terms, attribution and redistribution rules before use. AI-generated output records default to license "unverified" because checkpoint/output license terms can differ.

## Catalog and export

    assetforge catalog --output assets
    assetforge pack --output assets --destination assets-export.zip

Only cataloged asset files, JSON sidecars and a manifest are packaged. Secret files and downloaded models are excluded.

## AI agent integration via MCP

Install the optional MCP dependency:

    python -m pip install -e ".[mcp]"

Copy examples/vscode-mcp.json to .vscode/mcp.json and adjust the Python interpreter path to your virtual environment. Enable the server in your editor's MCP settings.

MCP tools:

- generate_image: create a raster image via local ComfyUI and save it
- list_assets: retrieve the local asset catalog
- import_local_asset: copy an existing licensed file and record provenance

Environment variables:
- ASSETFORGE_COMFY_URL: default http://127.0.0.1:8188
- ASSETFORGE_LIBRARY: default ./assets
- ASSETFORGE_WORKFLOW: default packaged sd15-api.json

The bundled workflow requires CheckpointLoaderSimple, EmptyLatentImage, KSampler, SaveImage and separate CLIPTextEncode positive/negative nodes. Export custom workflows using ComfyUI API-format JSON. Flux, video, 3D and arbitrary custom-node graphs are not directly supported.

Example instruction for a coding agent: "Generate a forest background using my installed ComfyUI checkpoint, check the actual returned file, then use that file as an asset in my game. Report any tool errors."

## Tests

    python -m unittest discover -s tests -v

GitHub Actions runs the offline tests on Python 3.10, 3.12 and 3.13. These tests use a fake ComfyUI backend. Running and visually reviewing real model outputs requires your own local setup.

## Quality presets and Windows diagnostics

- [SDXL-ready 1024px manifest](examples/sdxl-quality-manifest.json) — requires your own licensed SDXL checkpoint; not downloaded automatically.
- [NEO system status test](scripts/neo-status.ps1) — checks the Python/CUDA environment and ComfyUI API.
- [Optional CUDA 13 updater](scripts/neo-upgrade-cuda13.ps1) — defaults to dry run. A manual opt-in is required, and the change is not yet validated on the PC.

## Security

Keep ComfyUI on localhost unless you have configured authentication/network controls. Give AI agents access only to approved project directories. Do not publish personal data, API keys, copyrighted assets or checkpoint weights without appropriate rights.

## License

MIT for the software source code. **Third-party models and generated/imported assets have independent licensing terms.** See [LICENSE](LICENSE).

## Dynamic model selection and preview-to-final gate (2026-12-05)

Mandatory for new generative image/video or AI editing/animation, not routine local editing. Existing privacy, rights, sandbox, manual submission and spending rules remain stricter where applicable. Historical model names, rankings and example settings are dated suggestions, never permanent defaults. This gate supersedes conflicting automatic fallback or one-stage generation guidance.

1. Before each new production job and each new paid attempt/final, check the current official catalog, live authorized account/tool model list, supported parameters and exact cost quote read-only. Record timestamp/source, model ID/version, availability, aspect ratio, duration, resolution, reference/audio support, credit/currency, licensing and access channel (web/MCP/API/local). Newest is not automatically best; subscriptions do not imply API entitlement. Mark unknowns NOT_VERIFIED; no cloud submission from stale guesses.
2. Reuse suitable assets and consider free local methods first. Compare 2–3 current suitable candidates when available (economy/balanced/quality), including preview/final settings, price and trade-offs; explain a sole candidate. Ask for explicit model/provider selection, draft settings, attempt limit, total credit ceiling and separate file/destination upload authorization where applicable. Do not re-ask a still-valid explicit approval for identical scope. Default additional spend is zero; unknown price is not permission.
3. Start with free storyboard, reference still, animatic or local proxy when feasible, then an authorized real model preview at the lowest cost that tests the critical risk: one image or short shot, lowest suitable supported resolution/quality/duration, one variant, preserving aspect/reference where needed. Never assume fixed 480p/5s support or lower price; if no free model preview is available, quote and request approval before spending.
4. Show the real viewable/playable preview and file/job ID; inspect relevant composition, identity/product consistency, text, motion, flicker/artifacts, audio and brief fit. Stop for user approval or revision of that actual preview. A queued job, text or storyboard is not model output. Fix only failed shots, change one main variable; stop and diagnose after two failures of the same hypothesis. Each attempt stays within explicitly approved count and budget.
5. Recheck live final model/settings and price; preserve accepted prompt, references, seed if supported, framing and movement. Compare real upscale/extend/regeneration options; upscale does not guarantee detail, regeneration does not guarantee identical frames. Present final quality/duration, method, any differences and total cost including attempts; obtain distinct final approval before generation. Upgrade only accepted shots; inspect actual final visually and technically. No automatic publication.
6. Ask before changing model/provider, references, cost, quality or attempt scope unless a specific still-valid fallback was expressly preapproved. Query pending/running/unknown job status; never blindly resubmit. Do not evade authorization, license, privacy or safety restrictions via fallback.
7. Keep a safe job record: verification time/source, candidates, model/settings, separate preview/final approvals, quoted/actual credits and remaining budget, prompt/reference version or hash, job ID, output path, QA and lessons. No secrets or private media in logs/commits. Reuse accepted assets rather than regenerate. Report missing live connection, output or tests as BLOCKED/NOT_VERIFIED.

Acceptance: no stale-model blind generation, no unknown-cost submission, no final without user model selection and reviewed real preview, no unauthorized credits/retry/publication. This is agent guidance, not a technical spending lock, newly installed integration or unattended automation.
