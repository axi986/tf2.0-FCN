# AGENTS.md

## Cursor Cloud specific instructions

This is a TensorFlow 2.0 semantic segmentation project (FCN-32s / DeepLabV3+) for road segmentation using the KITTI dataset. It is a flat Python project with no package manager manifest; dependencies are installed via pip.

### Environment requirements

- **`TF_USE_LEGACY_KERAS=1`** must be set before running any script. The code uses Keras 2.x APIs (e.g. `Lambda` with `output_shape`) that are incompatible with Keras 3.x. This env var is persisted in `~/.bashrc`.
- A `usercustomize.py` shim is installed in user site-packages to restore `scipy.misc.imread` and `scipy.misc.imresize` (removed in SciPy 1.3+). The shim delegates to Pillow. If `scipy` is reinstalled, verify the shim still loads.
- No GPU/CUDA is available in the cloud VM; all training runs on CPU. This is fine for verification but training the full KITTI dataset will be slow.

### Running scripts

All scripts are run from the repository root:

```bash
export TF_USE_LEGACY_KERAS=1
python3 train.py   # Train (requires data in data/train/)
python3 test.py    # Inference (requires data in data/test/ and trained weights in weights/)
```

### Data

The KITTI road dataset must be downloaded externally and placed under `data/` matching the paths in `config.py`. For quick verification, create synthetic images in `data/train/img/`, `data/train/label/`, and `data/test/`.

### Key files

| File | Purpose |
|------|---------|
| `config.py` | Hyperparameters and data paths |
| `dataload.py` | Data loading + preprocessing (uses `scipy.misc.imread`/`imresize`) |
| `model.py` | FCN-32s model (VGG16 backbone) |
| `deeplab.py` | DeepLabV3+ model (ResNet50 backbone) |
| `train.py` | Training entry point |
| `test.py` | Inference entry point |
