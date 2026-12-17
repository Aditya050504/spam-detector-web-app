# spam-detector-web-app
# Spam Message Detector

## Run it
pip install -r requirements.txt
python app.py

## Model card
**Purpose:** Classifies SMS messages as spam or not spam, for learning and demonstration.

**Model:** TF-IDF + Multinomial Naive Bayes

**Data:** __ (source of your dataset), __ messages, 80/20 train/test split

**Metrics (spam class, test set):** Precision __, Recall __, F1 __

**Limitations**
- Trained mainly on English SMS, so other languages may be misclassified.
- The data may be old, so newer scam styles can be missed.
- It only looks at words, not the sender or where links lead.

**Do not use for:** automatically blocking or deleting messages, or deciding whether a banking or security message is safe.

## Screenshots
![Valid input](screenshot_valid.png)
![Invalid input](screenshot_invalid.png)
