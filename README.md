# Moroccan Darija OCR

An experimental optical character recognition project for Arabic-script Moroccan Darija, combining image preprocessing, text recognition and Arabic text normalization.

## Architecture

```mermaid
flowchart LR
 A[Input image] --> B[OpenCV grayscale and denoising]
 B --> C[EasyOCR Arabic model]
 C --> D[Whitespace cleanup]
 D --> E[Arabic normalization]
```

## Technology
Python, OpenCV, EasyOCR, PyTorch, FastAPI and Streamlit.

## Quick start
From the repository root, in a Python virtual environment:

```bash
pip install -r requirements.txt
python app.py
```

The script processes the example images in `images/` and prints raw and normalized OCR output. EasyOCR may download model weights on first use.

## Repository guide
- `ocr.py`: CPU-based Arabic OCR and image preprocessing.
- `correction.py`: Arabic normalization.
- `app.py`: example inference script.
- `fastapi_app/` and `local_dashboard.py`: interface experiments.
- `notebook/`: experimentation.
- CRNN checkpoints: research artifacts, distinct from the EasyOCR inference path above.

## Evaluation and limitations
This is an experimental project. No independently verified character error rate or word error rate is reported here. Evaluate on a held-out Darija dataset before making accuracy claims; handwriting, image quality and dialect variation can affect results. Review dataset provenance and permissions before redistribution.
