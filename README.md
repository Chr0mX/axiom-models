# Axiom models

ONNX models for [Axiom AI Aimbot](https://github.com/Chr0mX/Axiom-AI-Aimbot). The app lists them in
**Model → Model Library** and downloads the ones you pick; nothing here is meant to be downloaded by hand.

| Folder | Becomes | Contents |
|---|---|---|
| `Model/` | `Model/` in Axiom | detection models |
| `Model_Hud/` | `Model_Hud/` in Axiom | weapon/HUD models |

## How it is published

Pushing to `main` (changes under `Model/`, `Model_Hud/`) runs **Publish models** (`.github/workflows/publish-models.yml`).
It builds `manifest.json` (file name, size, SHA-256, input size, precision, classes), uploads every model and then the
manifest to the release tagged [`models`](../../releases/tag/models). The app verifies the size and SHA-256 of every
download.

- **Add a model:** drop the `.onnx` into `Model/` (or `Model_Hud/`) and push.
- **Names are permanent.** Axiom caches the TensorRT engine by file name, so new weights need a new file name.
  An existing file is never replaced in a user's folder.
- Files with identical content are listed once (the shortest name wins).
- Run it by hand: **Actions → Publish models → Run workflow** (tick *dry run* to only see the plan).
