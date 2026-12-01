# COM713 – Intelligent HR Automation

A research prototype developed for the MSc Computer Science module COM713 Advanced Data Structures and Algorithms.

## Project overview

This project explores a hybrid NLP and algorithmic approach for classifying, prioritising and routing employee requests across six HR functions:

1. Leave management
2. Employee queries
3. Payroll queries
4. Attendance management
5. Training requests
6. Recruitment requests

The prototype uses text preprocessing, TF-IDF feature extraction and a Linear Support Vector Machine (SVM), with a Multinomial Naive Bayes baseline. It also demonstrates object-oriented request modelling, dictionary-based request storage, heap-based priority ordering and human-review routing.

## Dataset

The file `COM713_Intelligent_HR_Request_Dataset.csv` contains 120 labelled examples, with 20 examples in each of the six categories.

**Important provenance statement:** This is a project-generated synthetic dataset. It is not an externally collected, open-source, or real employee dataset. It contains no genuine employee records. The additional examples were authored for the prototype and labelled for experimental classification.

The dataset is intended for academic demonstration and reproducibility. Results obtained using it should not be interpreted as evidence of performance on real organisational HR requests.

## Dataset fields

| Field | Description |
|---|---|
| `request_id` | Unique request identifier |
| `request_text` | Synthetic example request text |
| `category` | One of the six HR categories |
| `source_type` | Provenance marker where present |

## Reproducibility

The accompanying Jupyter Notebook contains the implementation and experiment workflow. It should be run in order, starting with library imports and dataset loading, followed by preprocessing, model training, evaluation, request processing, data-structure tests and timing experiments.

Typical dependencies include Python, pandas, NumPy, Matplotlib and scikit-learn.

## Responsible use and limitations

- The dataset is synthetic and small.
- Evaluation metrics are specific to the notebook's held-out synthetic test split.
- Classification confidence derived from SVM decision scores is not a calibrated probability unless a calibration procedure is explicitly applied.
- The prototype is not connected to live HR, payroll, attendance or recruitment systems.
- Sensitive, uncertain or consequential requests should be referred to a human HR professional.
- The prototype must not make employment, pay, disciplinary or other consequential decisions.

## Academic context

Prepared for COM713 – Advanced Data Structures and Algorithms, MSc Computer Science.

This repository provides the project-generated dataset and its provenance documentation. It does not claim that the synthetic dataset satisfies any requirement for an externally sourced dataset; acceptance of synthetic data should be confirmed with the module leader.
