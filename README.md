# Employee Sentiment Analysis

> TODO: One-paragraph summary of the project and your key findings.

## Setup
```bash
git clone <your-repo-url>
cd employee-sentiment-analysis
pip install -r requirements.txt
python -m textblob.download_corpora
cp .env.example .env
```
Put the dataset in `data/`.

## Usage
```bash
jupyter notebook notebooks/sentiment_analysis.ipynb
```
Run all the cells from top to bottom.

## Methodology
1. **Sentiment labeling:** TODO (TextBlob polarity and the thresholds you chose)
2. **EDA:** TODO
3. **Monthly sentiment scoring:** TODO (scoring rule)
4. **Employee ranking:** TODO
5. **Flight risk identification:** TODO (definition used)
6. **Linear regression:** TODO (features, target, results)

## Key Findings
- TODO: Top 3 positive and negative employees
- TODO: Flight-risk employees
- TODO: Model performance (R², coefficients)

## Author
TODO: Your name
