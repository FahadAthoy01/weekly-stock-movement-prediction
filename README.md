# Weekly stock movement prediction

CSE445 project, Group 9: Md Fahad Islam Athoy, Md. Faeim Hasan Shuvo, Ahnaf Tajwar Rawnak

Will a stock end this week higher (UP) or lower (DOWN) than it ended last week? We test 12 machine learning algorithms on 20 large US stocks, and we make the prediction at three different moments.

| Method | When we predict | What the model knows | Best algorithm | Accuracy | Simple rule |
| --- | --- | --- | --- | --- | --- |
| 1 | Before the week | The 31 days before the week | Hist gradient boosting | 56.2% | 55.1% |
| 2 | After Monday's close | The 31 days + Monday | Hist gradient boosting | 65.3% | 64.8% |
| 3 | After Wednesday's close | The 31 days + Monday to Wednesday | Random forest | 76.3% | 76.1% |

Accuracy is measured on 2022-2025. "Best" here means the highest score in those years. The simple rule for Method 1 is "always say UP". For Methods 2 and 3 it is "say UP if the stock is up so far this week".

**Main finding:** accuracy grows as more of the week is known, but no algorithm clearly beats the simple rule.

![How the project works](images/method.png)

## Files

| File | What it is |
| --- | --- |
| [weekly_up_down_kaggle.ipynb](weekly_up_down_kaggle.ipynb) | All the code, tables and charts |
| [report/](report/) | The project report (PDF and Word) |
| [requirements.txt](requirements.txt) | Python packages |

## Scores of the 12 algorithms

Accuracy on 2022-2025, from our Kaggle run.

| Algorithm | Before the week | After Monday | After Wednesday |
| --- | --- | --- | --- |
| Hist gradient boosting | 56.2% | 65.3% | 76.2% |
| LightGBM | 55.8% | 65.1% | 76.2% |
| Bagged trees | 55.9% | 65.2% | 76.0% |
| XGBoost | 55.8% | 65.0% | 76.0% |
| Extra trees | 55.5% | 65.3% | 75.9% |
| CatBoost | 55.0% | 65.1% | 76.2% |
| AdaBoost | 55.1% | 64.8% | 75.8% |
| Random forest | 53.9% | 65.3% | 76.3% |
| Decision tree | 55.0% | 64.3% | 76.1% |
| LR | 53.9% | 65.2% | 75.6% |
| LDA | 54.0% | 64.8% | 74.7% |
| Naive Bayes | 53.8% | 64.3% | 74.4% |
| **Simple rule** | **55.1%** | **64.8%** | **76.1%** |

The notebook in this repository was run with newer library versions, so some scores differ from this table by up to 0.3 points. Its final table also includes pairs of algorithms and picks the winner on 2000-2021 only. That gives 54.1%, 65.3% and 75.9%.

## Data

The data has one row per stock per week (101,539 rows, 194 stocks, 1995-2025). The inputs were calculated from Yahoo Finance daily prices. The 174 extra stocks help with training only, and every score is for the 20 project stocks.

The data file is **not in this repository**, because we do not have a licence to share it. Ask a group member for `weekly_kaggle_data.csv.gz`.

## How to run

On Kaggle: import the notebook, add the data file with **Add Input**, choose CPU and click **Run All**. It takes about 40 minutes.

On a computer: put the data file in the same folder as the notebook, then run:

```bash
pip install -r requirements.txt
jupyter notebook weekly_up_down_kaggle.ipynb
```

## Fair testing

Each model is trained only on years before the ones it predicts. We looked at 2022-2025 several times during the project, so it is not a completely fresh test. The 20 stocks are today's large winners, which also makes the results look a little better than they would for a random stock.

This is a course project, not investment advice.
