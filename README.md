# Arabic Short Answer Evaluation

A CS463 Natural Language Processing project that uses AraBERT to grade Arabic short answers as incorrect, partially correct, or correct. It also uses multilingual MiniLM to suggest concepts that may be missing from an answer.

## Project files

| File | Purpose |
| --- | --- |
| `Arabic_Short_Answer_Evaluation_Colab.ipynb` | Runs data preparation, model training, baseline comparisons, and feedback evaluation. |
| `data.zip` | Contains the AR-ASAG dataset and preprocessing dependencies. |
| `feedback_annotations.csv` | Contains concept labels and clarity and usefulness ratings for the feedback examples. |

## Run in Google Colab

1. [Open the notebook in Colab](https://colab.research.google.com/github/omert3008-dotcom/arabic-short-answer-evaluation/blob/main/Arabic_Short_Answer_Evaluation_Colab.ipynb).
2. Go to **Runtime → Change runtime type** and select a GPU.
3. Select **Runtime → Run all**. The notebook downloads both input files from GitHub automatically.
4. See **Section 11** for grading results, **Sections 13–14** for feedback results, and **Section 15** for an example.

The notebook trains the model in Colab and saves the model and results in `arabic_grading_outputs/`. No model download is required before running it.
