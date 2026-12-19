# Aircraft Damage Classification & Captioning ✈️

**Classify aircraft damage (dent vs crack) with a pretrained VGG16, then describe the photo in words with a pretrained Transformer captioning model.**

![Python](https://img.shields.io/badge/Python-3.12-blue) ![TensorFlow](https://img.shields.io/badge/TensorFlow-orange) ![Transformers](https://img.shields.io/badge/Hugging%20Face-Transformers-yellow)

IBM AI Engineering Professional Certificate — Course 2 (Introduction to Deep Learning & Neural Networks) final project, by **Hafiz Muhammad Hamza Khalid**. Graded **25/25**.

## Results

| Part | Model | Result |
|---|---|---|
| Damage classification | VGG16 (pretrained, fine-tuned head) | **Test accuracy 84.38%** (loss 0.4364) |
| Image captioning | Pretrained Transformer captioner | e.g. *"this is a detailed photo showing the damage to the fuselage of the aircraft"* |

## What the notebook does

1. **Classification:** loads the aircraft-damage dataset, preprocesses images, builds a classifier on pretrained **VGG16** features, trains and evaluates it (accuracy/loss curves, test evaluation, prediction plots).
2. **Captioning:** runs a pretrained Transformer image-captioning model on aircraft photos and compares generated captions/summaries against the images.

The notebook is fully executed (87 cells, 0 errors) — outputs, training curves and sample captions included.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook Final_Project_Classification_and_Captioning.ipynb
```

Dataset: IBM Skills Network aircraft-damage dataset (downloaded inside the notebook from the course link).

## Author

**Hafiz Muhammad Hamza Khalid** — BSCS, Lahore Garrison University · [@HxSageterrius](https://github.com/HxSageterrius)

Code: MIT License (see `LICENSE`). Pretrained models remain under their original licenses.
