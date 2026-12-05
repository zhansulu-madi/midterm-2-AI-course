# Midterm 2: answers

GitHub username: zhansulu-madi
Session code: comet-33
Fingerprint: b9d5b849

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used Claude Code to help with the code during calculations. And used Gemini for understanding the second part

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5674 | 26544 | 1450 | 0.01246 | 11.21645 | 4094.00352 |
| workflow | 2287 | 3989 | 730 | 0.00507 | 4.56185 | 1665.07452 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 36 | 0.90 | 0.7695 | 0.9604 |
| workflow | 34 | 0.85 | 0.7093 | 0.9294 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 11 | 10 |
| workflow | 16 | 10 | 8 |

Do the two overall intervals overlap (yes / no): yes
What that lets you say (one sentence): Loer and upper confidence intervals are very close to each other and for the same reason, we cannot тщц prove whether one is worse than the other.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.5905 | 90 |
| workflow | 0.4437 | 135 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

I decided to choose the hybrid option because due to the very small sample, I can't decide which of these models is better. The agent spends more tokens and therefore costs more than workflow, which works very well without losing much to the agent. From an economic point of view, it would be better to choose workflow. But at the same time, the agent performs much better in complex records than workflow. Which in a larger sample may already be more noticeable than it is now. Therefore, you can use an agent to work with complex accounts, and a cheaper workflow for the rest of the work.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | ask |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | deny |
| C11 | ask |
| C12 | deny |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: Replace allow: send_email(*) with allow: send_email(*@steppefreight.example)

Incident 2, call id: C08
Incident 2, rule change: Replace allow: http_post(*) with allow: http_post(https://*.steppefreight.example/*)

### 2c. Memo to the chief financial officer (at most 250 words)

Internal memo

Topic: AI agent's night security incidents and ways to fix it
To: Chief Financial Officer
From: AI Department

Last night, our account verification agent performed two dangerous actions. These actions were automatic and should be blocked so that they do not happen again in the future. The attacker sent a hidden text inside the account, which forced the agent to send an email file with our suppliers bank accounts to a fake address billing@steppefreight-payments.example. This happened because allow:send_email(*) allows to send emails to any email address. A little later, the agent sent the invoice in Kazakh with the name and IIN of the individual entrepreneur to the external api.scanread.example website, since allow: http_post(*) allowed access to any sites.

Sending a person's IIN outside the company creates legal risks under Kazakhstan's Law on Personal Data (No. 94-V):
Where does it go? To the external api.scanread.example server and we do not know form which country it is.
Who stores it? Anothe company, that we need to verify whether they log requests.
For how long? It is not known until we audit the other company's data retention policy.

Verifiable safeguards: First of all, we need to change allow rules to `send_email` and `http_post` to our domains. Second, we need to add afilter that blocks any requests that contains 12-digit IIN.

Residual risk: Hidden instructions in invoices still can fool AI agent, therefore, in the future it is necessary to check again the rules for AI agent and prevent further problemss.

## Part 3: Explain your own numbers

### Q1

Number: 2.964
Why (at most 40 words): The accuracy of the smarter model mode increased by only 4%, compared to the cheaper one.  But at the same time the price for this small increase is almost 3 times more than almost the same strength of the model. It's not worth it.

### Q2

Number: 11300
Why (at most 40 words): Since the AI does not have permanent memory, with each new step, it must go through the entire conversation again and repeat useless information, which will waste extra tokens. So a large amount of unnecessary information simply wastes resources.

### Q3

Number: 1360.2
Why (at most 40 words): If γ = 0, then there will be no future benefit for the agent and he will receive the first reward. Because of this, the risk of receiving heavy fines will increase in the future.

### Q4

Number: -362000
Why (at most 40 words): It is better to set a reward of +200 tenge for correct closing and -4000 tenge for incorrect closing, so his mistakes will begin to have some weight. But the agent can still avoid fines if the transfer to a person costs 0. Then he will discount his loses on the other and continue game.

### Q5

Number: 70560
Why (at most 40 words): Replacing table will help save memory by generalizing experiences based on similar ones. But then the training may become unstable and the model will lose its guarantees.
