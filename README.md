# novapay-dev-qa-portfolio
# NovaPay · AI-Agent-Driven Bug Fix & Regression Testing on AWS

**Role:** Software Engineer (Dev & QA) · **Engagement:** hands-on, based on a real fintech scenario, on a payments
platform deployed in my own AWS account · **Stack:** Python · AWS Lambda · API Gateway · DynamoDB · pytest · Claude Code ·
Git/GitHub

![Solution architecture](architecture.png)

## The problem
A merchant reported a mismatch on a $10.59 purchase: the receipt said **$10.59**, the dashboard recorded **$10.58**.
In a payments platform, one cent off is a financial accuracy defect. The team's rule for money: every amount is a whole
number of cents, never a float.

## What I did (directing a team of AI agents)
- Set up a team of role agents in Claude Code (`qa-engineer`, `backend-developer`, defined as files in
  `.claude/agents/`) and a `CLAUDE.md` that states the money rule.
- Reproduced the defect with the exact cart: $4.85 + $3.55 + $2.19.
- Had the `qa-engineer` agent prove it with a regression test that failed (red) before any fix.
- Had the `backend-developer` agent run the root cause analysis and fix the money math on its own branch
  (`fix/one-cent-rounding`).
- Reviewed every plan before saying 'Go', reviewed the pull request myself, and merged it.
- My part, in my words: I asked the agents to make a plan on what steps were needed to review and provide a correction, listing
  them for my review and holding until I review and if ok, type 'Go' allowing the agents to complete the desired steps and
  listing the changes.

## Results
- **Root cause found:** Python adds 4.85 + 3.55 + 2.19 as `10.589999999999998`, and `int(price * 100)` cut it to
  1058 cents.
- **Fix:** money counted in whole cents from the start (`Decimal` with explicit `ROUND_HALF_UP`), in
  `app/api/novapay_api.py`.
- **Regression test:** `1 failed` (`assert 1058 == 1059`) before the fix, **8 passed** after.
- **Verified end to end on the live deployment:** deployed with `novapay deploy`, bought the same cart again: **$10.59** on
  the receipt and on the dashboard.
- **Shipped through review:** a pull request with a plain-words description, reviewed and merged.

## The test
~~~python
[paste your test here]
~~~

## Evidence
| What it shows | Screenshot |
|---|---|
| The agent's plan and my "go" | ![plan](01-plan-and-go.png) |
| The agents and CLAUDE.md with the money rule | ![agents](02-repository-with-money-rule.png) |
| The defect: receipt $10.59, dashboard $10.58 | ![bug](03[ab]-receipt-vs-dashboard.png) |
| The regression test, red then green | ![test](04-test-failing-vs-passing.png) |
| The live dashboard at $10.59 after the deploy | ![live](05-merged-pull-request-with-description-and-commit-history.png) |
| The merged pull request and the history | ![pr](06-live-NovaPay-after deploy.png) |

## How it works
1. Reproduce the defect with the exact cart in a copy of the app.
2. Prove it with a test that fails.
3. Fix the money math, run the tests until they pass, and deploy.
4. Buy the same cart again on the live app, then review and merge the pull request.

## What I learned
- The agents will perform the desired request to accomplish the desire goal, will follow a set rule and determine the
  best path at the time.  It will present the steps to accomplish the goal of correcting the problem and will not move
  forward until specifically approved by the human initiating the request.
- The presented plans by the agent are very concise and explaining exactly what is proposed to be done to reach the
  desired goal.  If there is an issue, a correction can be made by reissuing the commands and reviewing again until
  the human review is satisfactory.
- Making sure that the reported amounts match across all points of the process and make sure floating point math
  can cause reporting issues and can cause issues with final totals over a long period of time and missing deposits.

---
Tom Renz · www.linkedin.com/in/tirenz 

See the published story on [Medium.com](https://medium.com/@TomRenz/novapay-ai-agent-driven-bug-fix-regression-testing-on-aws-e9888b9e776c) 

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
