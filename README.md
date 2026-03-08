# Zero-Shot Waifu Classifier

This project classifies anime character wallpapers (images and videos) using **CLIP (ViT-B/16)** and organizes them into character folders based on visual similarity to reference images.


https://github.com/user-attachments/assets/ddd8359d-ab6f-442c-b6d6-22d733046b76


## Overview

- Uses image embeddings from CLIP for zero-shot style matching.
- Supports image files: `.jpg`, `.jpeg`, `.png`, `.bmp`, `.webp`.
- Supports video files: `.mp4`, `.avi`, `.mkv` (uses the middle frame).
- Auto-creates destination folders per character.
- Renames output files with label + index + resolution.
- Sends low-confidence predictions to `Others`.

## How It Works

1. Load CLIP model `ViT-B/16`.
2. Load one reference image per character from `reference/`.
3. Encode each input media file into an embedding.
4. Compute cosine similarity with all character reference embeddings.
5. Pick the character with the highest similarity score.
6. If score is below threshold (`0.30`), assign `Others`.
7. Move the file into the predicted folder and rename it.

## Project Structure

```text
zeroshot-waifu-classifier/
├─ main.ipynb
├─ environment.lock.yml
├─ README.md
├─ reference/
│  ├─ Castorice.jpg
│  ├─ Encore.png
│  └─ ...
└─ RESULTS/
   ├─ Castorice/
   ├─ Encore/
   └─ ...
```

## Character Labels

Current labels defined in the notebook:

- Castorice
- Encore
- Verina
- Nahida
- Kokomi
- Jinhsi
- Columbina
- Cheval
- Iuno
- Furina
- Kirara
- Miyabi
- Camellya
- Phoebe
- Fuxuan
- Sucrose
- Others
- Carlotta
- Ciaccona

## Installation

### Prerequisites

- OS: Windows (project currently tested on Windows).
- Python: 3.12
- Conda: Miniconda or Anaconda
- Optional but recommended: NVIDIA GPU with CUDA support
- GPU runtime option: CUDA Toolkit 12.9

### Option A (Recommended): Recreate from lock file

```bash
conda env create -f environment.lock.yml
conda activate zwc
```

If the environment already exists:

```bash
conda activate zwc
```

### Option B: Manual install (fallback)

If lock-based creation fails in your setup, create a clean env and install manually:

```bash
conda create -n zwc python=3.12 -y
conda activate zwc
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu129
pip install clip opencv-python pillow imagehash tqdm ftfy regex
```

> If you do not have CUDA, install CPU-compatible PyTorch from the official PyTorch selector, then continue with the remaining packages.

## Reference Data Setup

1. Put reference images in `reference/`.
2. Use exactly one image per character (more is possible only if you modify the notebook logic).
3. Filename must match label name exactly (case-sensitive on some systems), for example:
   - `Castorice.jpg`
   - `Furina.png`
   - `Miyabi.webp`
4. Supported reference extensions: `.jpg`, `.jpeg`, `.png`, `.webp`.

If a reference image is missing, that character will be skipped and a warning is printed.

## Usage

This project currently runs from the notebook `main.ipynb`.

### 1) Open notebook and select kernel

- Open `main.ipynb`.
- Select the `zwc` conda environment as the notebook kernel.

### 2) Configure directories

In the **Setting up Directory** cell, set:

- `SOURCE_DIR`: folder containing unsorted image/video files.
- `DEST_DIR`: folder where classified files will be moved.
- `REF_DIR`: path to your `reference/` folder.

Recommended safe setup:

- Keep `SOURCE_DIR` and `DEST_DIR` different.
- Use `RESULTS/` as destination to avoid mixing original and sorted files.

### 3) Run all cells

Run notebook cells top-to-bottom:

1. Import dependencies.
2. Load CLIP model.
3. Set directories and labels.
4. Build reference embeddings.
5. Process and sort all files in source folder.

### 4) Check outputs

Files are moved into `<DEST_DIR>/<PredictedLabel>/`.

Output filename format:

```text
<label>_<index>_<width>x<height>.<ext>
```

Example:

```text
furina_001_1920x1080.jpg
others_014_3840x2160.png
```

## Behavior Details

- Videos are represented by their middle frame.
- Similarity threshold is hardcoded at `0.30`.
- Duplicate-like visuals use perceptual hash (`phash`) tracking for stable base naming.
- Files are moved with `shutil.move` (not copied).
- If destination filename already exists, `_copy` is appended.

## Important Notes

- The notebook calls `model.cuda().eval()`, so it expects CUDA-enabled execution.
- For CPU-only usage, change that line to `model.eval()` and ensure tensors are sent to the correct device.
- Classification quality strongly depends on reference image quality and style consistency.

## Troubleshooting

### `ModuleNotFoundError: No module named ...`

- Confirm the notebook kernel is the `zwc` environment.
- Reinstall missing package in the active env.

### CUDA / GPU errors

- Verify CUDA-compatible PyTorch installation.
- Verify GPU drivers are up to date.
- If needed, run in CPU mode by adapting the CUDA-specific line.

### Very low accuracy

- Use cleaner and more representative reference images.
- Increase consistency between reference style and target dataset.
- Tune the threshold (`0.30`) for your dataset.

## Main Dependencies

- Python 3.12
- torch 2.8.0+cu129
- torchvision 0.23.0+cu129
- clip
- opencv-python
- pillow
- imagehash
- tqdm

For exact pinned versions, see `environment.lock.yml`.
