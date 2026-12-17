# Demand Backtest

Forecast the next period and compare three baselines with walk-forward validation.

**TIME SERIES** · Vanilla JavaScript · Local processing · No dependencies

**[Launch interactive demo ↗](https://jadon0509.github.io/Demand-Backtest/)**

## Run offline

Download [index.html](index.html) using GitHub's Download raw file button and open it in a modern browser. The sample runs immediately. Edit the input and click **Run analysis**. **Reset sample** restores the example.

One line of observations spaced at regular intervals, oldest first. Minimum six values.

```text
12,15,17,18,20,22,21,24,27,30,31,33
```

## Design and trade-offs

At each step, predict from prior observations only. Compare persistence, the trailing three-period mean and a local linear trend fitted to three points. Bars show mean absolute error relative to the worst model. Short histories may miss seasonality.

The pure function `analyze(input)` returns a headline, an interpretation and a list of labelled results. The UI renders user values with text nodes. Data stays in memory in this tab. Use synthetic examples for evaluation.

## Verify

Click **Run self-tests**. The following cases are embedded in the page.

| Input | Expected headline |
| --- | --- |
| 1,2,3,4,5,6 | Forecast 7.00 |
| 2,2,2,2,2,2 | Forecast 2.00 |
| 1,2 | Input rejected |

[Harshit Singh Jadon](https://www.linkedin.com/in/jadon-harshit-singh) · [Portfolio](https://jadon0509.github.io/)
