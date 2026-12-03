# Can It Be Reversed?

_How does the reversibility of an action affect our willingness to delegate it to an AI agent?_

[Full report](./report.pdf) — [Questionnaire](./questionnaire.md) — [Data](./data/responses.csv) — [Analysis](./analysis.py)

Imagine an AI agent that can access your files and automatically delete those it considers unnecessary. Would you allow it to do so without checking with you first? Would your answer change if you have the ability to restore those files? What if the agent could restore them for you?

I propose a framework for classifying the reversibility of an action performed by an AI agent, and examine it empirically through a questionnaire study.

## Framework

I distinguish between two properties of reversal: the _degree_ and the _actor_. They refer to how much of the original state can be restored and who can perform the restoration, respectively.

| State | Degree                | Actor |
| ----- | --------------------- | ----- |
| S0    | Irreversible          | None  |
| S1    | Partially reversible  | Human |
| S2-H  | Completely reversible | Human |
| S2-A  | Completely reversible | Agent |

## Study

A total of 47 participants evaluated eight hypothetical scenarios across two domains, client messaging and file deletion, under each of the four reversibility states.

For each scenario, participants rated the following on a 1-7 Likert scale:

- How willing would you be to let the AI agent do this action without asking you first?
- How risky does letting the agent do this feel?
- How much would the possibility of something going wrong bother you?
- If the agent got this wrong, how easily could the outcome be reversed?

| Participants | Scenarios | Observations | Ratings |
| ------------ | --------- | ------------ | ------- |
| 47           | 8         | 376          | 1504    |

## Findings

Complete recovery produced the largest increase in willingness to delegate. Moving from partial to complete reversal increased willingness by 1.17 points on the 1-7 Likert scale.

Other important findings:

- Allowing a reliable agent to perform complete reversal increased willingness further by 0.38 points.
- On average, a participant's own rating of ease of reversal predicted willingness, risk, and bother more accurately than the task and theoretical state alone.

## Reproducing the results

It is recommended that you create a virtual environment. The following are bash commands performed on a Linux machine.

First, clone the repo. I usually use HTTPS:

```bash
git clone https://github.com/mrnng/can-it-be-reversed.git
```

Go inside the directory and create a virtual environment:

```bash
cd can-it-be-reversed
python3 -m venv .venv
```

Activate the virtual environment and install the required dependencies:

```bash
source .venv/bin/activate
pip install numpy pandas scipy statsmodels scikit-learn
```

Run the analysis. The script creates a `results/` folder and outputs to it:

```bash
python3 analysis.py
```
