# Medical Transcription -> ICD-10 Extraction (OpenAI)

This project uses the OpenAI API to extract structured medical information from free-text clinical transcriptions, then maps the extracted *recommended treatment/procedure* to likely ICD-10 codes.

## What's inside

- `notebook.ipynb`: The main workflow (function calling with the OpenAI API)
- `data/transcriptions.csv`: Input dataset
  - `medical_specialty`
  - `transcription`
- `images/`: Example/static assets (not required for running the notebook)

## How it works (high level)

1. For each transcription, the notebook asks the model to return:
   - `Age` (integer)
   - `Recommended Treatment/Procedure` (string)
   If a field is missing, it uses the value `Unknown`.
2. If `Recommended Treatment/Procedure` is not `Unknown`, the notebook asks the model for the relevant ICD-10 codes.
3. The results are combined into a structured dataframe with:
   - `Age`
   - `Recommended Treatment/Procedure`
   - `Medical Specialty`
   - `ICD Code`

## Setup

### 1) Install Python packages

From the project folder:

```powershell
py -m pip install pandas openai
```

### 2) Configure your OpenAI API key

Set `OPENAI_API_KEY` in your environment. For example, in PowerShell:

```powershell
$env:OPENAI_API_KEY="YOUR_API_KEY_HERE"
```

The notebook uses `from openai import OpenAI` and `client = OpenAI()`, which reads the key from the environment.

## Run

Open `notebook.ipynb` and run the cells in order.

The notebook reads:

- `data/transcriptions.csv`

and produces `df_structured` in memory.

## Notes / limitations

- ICD-10 coding from free-text is probabilistic. Treat results as suggestions, not medical billing-grade outputs.
- The code currently prints/keeps ICD codes as text (the ICD output may be a list-like string depending on the model response).
- Ensure your OpenAI API usage/costs are acceptable, since the notebook may call the API once per row (plus a second call for ICD codes).

