# Where do new accounts get stuck?

[**Open the demo**](https://bsaikrishnapm-source.github.io/workflow-adoption/demo/) · [Experiment plan](EXPERIMENT.md) · [Walkthrough](DEMO_GUIDE.md) · [Validation](VALIDATION.md)

*Independent product case study by Sai Krishna Banda · Synthetic data*

**Test a connector checklist first.** Eight of 20 self-serve accounts never connect a system. Before funding a broader onboarding redesign, I would test whether showing required permissions and a retry path helps more teams complete useful work.

## Follow 40 accounts through onboarding

Activation means three successful workflow runs within seven days of signup. Each synthetic account has a full observation window. Compare **Self-serve** and **Assisted** in the demo, then change the observation cutoff to see which accounts still qualify.

| Segment | Signup | Connected | First workflow | Activated | Activation |
| --- | --- | --- | --- | --- | --- |
| Self-serve | 20 | 12 | 8 | 4 | 20% |
| Assisted | 20 | 18 | 15 | 12 | 60% |
| Total | 40 | 30 | 23 | 16 | 40% |

The largest overall loss is at connection, where 10 accounts drop out. The 40-point activation gap could reflect different starting intent or complexity. These cohorts cannot establish what assistance caused.

## How large is the opportunity?

If four additional self-serve accounts connect and the current 4-in-12 downstream activation rate holds, the model adds about **1.3 activations per 20 signups**. That assumption is fragile. The customers who needed help may also struggle to build their first workflow.

## How I would test it

Randomize 600 eligible self-serve accounts equally between the current experience and a checklist. Wait seven days for the last account to mature. Track activation, repeated failures and support demand. The [experiment plan](EXPERIMENT.md) sets out the assumptions and decision rule. The test has yet to run.

[Account data](data/accounts.json) · [Event stream](data/events.json) · [Data definitions](DATA.md)

## Reproduce the analysis

From a local copy of this repository, run the Python baseline and JavaScript checks with Python 3 and Node.js 20+. Both use built-in libraries.

```sh
python3 reproduce.py
node --test test_demo.cjs
python3 export_data.py --output exports
```

The last command writes the scenario inputs to CSV and replaces matching exports. For offline use, open [demo/index.html](demo/index.html) with the rest of the folder intact. The simulation runs locally and resets on refresh.

[Python analysis](reproduce.py) · [Browser logic](demo/engine.js) · [All case studies](https://github.com/bsaikrishnapm-source/bsaikrishnapm-source/blob/main/PORTFOLIO.md) · [Sai Krishna Banda](https://github.com/bsaikrishnapm-source)
