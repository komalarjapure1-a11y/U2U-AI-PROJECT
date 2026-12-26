# AI Cyber Guardian: Intelligent Intrusion Detection

A dense neural network (TensorFlow / `tf.keras`) that classifies network flows as benign or as one of seven attack families, trained on CIC-IDS2017.

## Files

| File | What it is |
| --- | --- |
| `AI_Cyber_Guardian_Intrusion_Detection.ipynb` | Reproducible notebook, saved with its outputs: dataset download, cleaning, 70/15/15 split, baselines, training, evaluation, failure cases, export |
| `cyber_guardian_best.keras` | Trained TensorFlow model (best checkpoint by validation loss) |
| `sample_test_flows.csv` | 3,007 flows from the held-out test set, in the original CSV format, for the demonstration |
| `metrics.json` | Evaluation numbers written by the notebook |
| `requirements.txt` | Python packages needed to run the notebook |

## Run the notebook

```
pip install -r requirements.txt
jupyter notebook AI_Cyber_Guardian_Intrusion_Detection.ipynb
```

The first run downloads the dataset archive (about 225 MB) into `data/` and writes the model and other files into `artifacts/`. Training takes a few minutes on a laptop CPU and needs about 8 GB of memory.

## Results on the held-out test set (424,182 flows)

| Model | Accuracy | Macro F1 | Attack precision | Attack recall |
| --- | --- | --- | --- | --- |
| Majority class (always Benign) | 80.32% | 11.14% | 0.00% | 0.00% |
| Logistic regression | 95.24% | 57.89% | 82.20% | 97.05% |
| Dense neural network | 99.56% | 86.40% | 97.90% | 99.94% |

Weakest point: the Bot class has 98% recall but only 38% precision, so most of the model's Bot alerts are benign flows. See the failure-case section of the notebook.

## Demonstration application

The web application loads the trained weights, takes a flow CSV (for example `sample_test_flows.csv`) and shows the attack classifications, precision, recall, F1-score and a confusion matrix. It only reads recorded files; it never scans or attacks a network.

## Dataset citation

CIC-IDS2017, Canadian Institute for Cybersecurity, University of New Brunswick. https://www.unb.ca/cic/datasets/ids-2017.html

Iman Sharafaldin, Arash Habibi Lashkari and Ali A. Ghorbani, "Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization", 4th International Conference on Information Systems Security and Privacy (ICISSP), Portugal, January 2018.
