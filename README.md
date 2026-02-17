# html-creator

Small utility to clean Google Colab metadata from a Jupyter Notebook (`.ipynb`) and export it to HTML.

## What it does

- Removes problematic notebook metadata (e.g. `metadata.widgets`) that can break rendering/conversion
- Exports the cleaned notebook to an HTML file using `nbconvert`

## Requirements

- Python 3.10+
- Jupyter installed (for `nbconvert`)

```bash
pip install jupyter
```

## Usage (Google Colab)

1. Mount Google Drive (optional, if your notebook is stored there).
2. Set the notebook path.
3. Run the script to clean metadata and export to HTML.

## Example
```bash
from google.colab import drive
drive.mount("/content/drive")

NOTEBOOK_PATH = "/content/drive/MyDrive/Deep Learning/20251_PEC2_Enunciado_es.ipynb"
```
Then run:
```bash
jupyter nbconvert --to html "$NOTEBOOK_PATH"
```
## Notes
- This project is a lightweight utility created to support notebook sharing and reproducibility.
- It is safe by default: it only modifies the specified notebook file.
