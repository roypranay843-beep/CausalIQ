# CausalIQ

Which 20% of customers should a retailer email to generate additional revenue? CausalIQ uses a randomized marketing experiment to compare a Ridge T-learner, a previous-buyer targeting rule, and random selection at the same email budget.

## Results

The experiment assigned 64,000 customers to three groups. The analysis uses the 42,693 customers assigned to the women's merchandise email or the no-email control. The email generated an estimated 3.11 additional buyers per 1,000 customers, with a 95% interval of 1.50 to 4.72.

| Final test comparison | Estimated revenue per 1,000 emails |
| --- | ---: |
| Model targeting vs sending no email | $456.72 |
| Random targeting vs sending no email | $131.62 |
| Model advantage over random targeting | $325.10 |
| Approximate 95% interval for the advantage | −$372.11 to $1,022.31 |

The model ranked customers by the difference between two predicted spending amounts, using only attributes available before the campaign. At a budget of 2,561 emails the estimated advantage was about $833. The interval includes zero. The test split had already been reviewed for the purchase-history rule, so a new randomized campaign would strengthen the evidence. Revenue excludes marketing costs and product margins.

## Run the notebook

Open CausalIQ.ipynb in Google Colab and run the cells from top to bottom. For a local run with Python 3.11 or 3.12:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab CausalIQ.ipynb
```

The notebook loads the public CSV from a mirror. For offline use, download the original CSV, name it hillstrom.csv, and place it beside the notebook. Keep the source row order to reproduce the seeded splits. The final cell provides an interactive campaign-size calculator.

## Data

Kevin Hillstrom, MineThatData E-Mail Analytics and Data Mining Challenge (2008). Outcomes are visits, purchases and total spending over two weeks. [Experiment description and original dataset](https://blog.minethatdata.com/2008/03/minethatdata-e-mail-analytics-and-data.html)
