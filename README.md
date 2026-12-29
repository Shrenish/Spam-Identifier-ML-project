# SMS Spam Identifier — Multinomial Naive Bayes

This repository contains a Jupyter Notebook that trains and evaluates a text classifier for distinguishing spam SMS messages from legitimate messages.

## Model workflow

The notebook follows this pipeline:

1. Load the SMS Spam Collection dataset.
2. Convert the labels into binary classes (`ham = 0`, `spam = 1`).
3. Split the messages into training and test sets using an 80/20 split and `random_state=1`.
4. Convert message text into token-count features with `CountVectorizer`.
5. Train a `MultinomialNB` classifier.
6. Evaluate predictions with accuracy, precision, recall, and a confusion matrix.
7. Try the trained model on example ham and spam messages.

## Dataset

The notebook uses the [SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) dataset. It expects a file named `SMSSpamCollection` and includes a Google Colab upload cell to load it.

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

1. Open `Multinomial_nb_Spam_Identifier.ipynb` in [Google Colab](https://colab.research.google.com/) or a local Jupyter environment.
2. Obtain the SMS Spam Collection dataset from the linked UCI source.
3. Run the notebook cells in order.
4. When prompted by the upload cell, upload the dataset file named `SMSSpamCollection`.
5. Review the evaluation metrics and confusion matrix.

For a local environment, install the notebook dependencies:

```bash
python -m pip install pandas scikit-learn matplotlib scikit-plot notebook
```

## Repository contents

```text
.
├── Multinomial_nb_Spam_Identifier.ipynb
├── README.md
└── LICENSE
```

## Scope

This is a notebook-based machine-learning exercise. It is separate from the Spam Manager Project, which adds a CLI workflow and a SQLite-backed message-signature feedback mechanism.
