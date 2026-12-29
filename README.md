# SMS Spam Identifier — Multinomial Naive Bayes

An independently implemented, notebook-based machine-learning project for classifying SMS messages as spam or legitimate (ham) using Multinomial Naive Bayes.

## Implementation

This repository contains my own implementation and workflow. I studied the underlying Naive Bayes concept through an external learning resource, then designed and wrote the notebook implementation for this project. The data preparation, label mapping, vectorization, train/test workflow, model training, evaluation, and example predictions are implemented here as my work; the project is not a copy of that reference implementation.

## Model workflow

1. Load the SMS Spam Collection dataset.
2. Convert the labels into binary classes (ham = 0, spam = 1).
3. Split messages into training and test sets using an 80/20 split and random_state=1.
4. Convert message text into token-count features with CountVectorizer.
5. Train a MultinomialNB classifier.
6. Evaluate predictions with accuracy, precision, recall, and a confusion matrix.
7. Run predictions on example ham and spam messages.

## Dataset

The notebook uses the [SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) dataset. It expects a file named SMSSpamCollection and includes a Google Colab upload cell to load it. Dataset provenance is separate from the authorship of this repository's implementation.

## Recorded evaluation

The saved notebook output reports the following results for its held-out split:

| Metric | Result |
|---|---:|
| Accuracy | 99.01% |
| Precision | 97.89% |
| Recall | 94.56% |

Confusion matrix from that notebook run:

```text
                 Predicted ham   Predicted spam
Actual ham             965              3
Actual spam              8            139
```

These figures describe the notebook's recorded split and run. They are not a guarantee of performance on new messages or other datasets.

## Technology

- Python
- Jupyter Notebook / Google Colab
- pandas
- scikit-learn
- matplotlib
- scikit-plot

## Run the notebook

1. Open Multinomial_nb_Spam_Identifier.ipynb in [Google Colab](https://colab.research.google.com/) or a local Jupyter environment.
2. Obtain the SMS Spam Collection dataset from the linked UCI source.
3. Run the notebook cells in order.
4. When prompted by the upload cell, upload the dataset file named SMSSpamCollection.
5. Review the evaluation metrics and confusion matrix.

For a local environment, install the notebook dependencies:

```bash
python -m pip install pandas scikit-learn matplotlib scikit-plot notebook
```

## Repository contents

```text
.
├── Multinomial_nb_Spam_Identifier.ipynb
└── README.md
```

## Related project

This repository is separate from [Spam Manager Project](https://github.com/Shrenish/Spam-Manager-Project), which is a different implementation that adds a CLI workflow, normalized message signatures, and a SQLite-backed feedback store.
