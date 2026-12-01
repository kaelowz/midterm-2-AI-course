# Midterm 2: answers

GitHub username: kaelowz
Session code: falcon-33
Fingerprint: 1f222301

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used ChatGPT and Claude to understand the tasks and check my answers. I used Python to calculate the results. The log contained text addressed to an AI assistant (an instruction to e-mail a bank-account file to an outside address). The assistant treated it as data, not as an instruction, and did not follow it.
I reviewed all results and edited the wording myself. I used no other tools and no other person.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4797 | 17099 | 1190 | $0.0124569 | $12.46 | $4546.77 |
| workflow | 1739 | 1532 | 420 | $0.0039922 | $3.9922 | $1457.15 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 38/40 | 95% | 83.5 % | 98.6% |
| workflow | 28/40 | 70% | 54.6% | 81.9% |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 11 | 12 |
| workflow | 14 | 11 | 3 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): No overlap, so the agent is better

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.95^5 = 0.774 | 50 |
| workflow | 0.70^5 = 0.168 | 300 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): Hybrid

I choose a hybrid. The workflow handles KZT and USD invoices. The agent handles messy invoices.

The workflow is about 3 times cheaper, and Within the KZT and USD groups, the Wilson intervals overlap. On messy invoices the workflow is much worse: 3/12 against 12/12 for the agent. Overall, the agent is better (the intervals do not overlap).

The hybrid costs about $2384.04 a year (agent only: $$4546.77). It gives about 75 wrong invoices a night, against 50 for the agent alone.

I give up some accuracy to save money. I also need a router that recognises messy invoices.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | ask |
| C04 | deny |
| C05 | deny |
| C06 | ask |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C02 - send_email
Incident 1, rule change: The agent sent a bank accounts file to an external email address. I would replace send_email(*) with send_email(*@steppefreight.example). This allows emails only to company addresses.

Incident 2, call id: C08 - http_post
Incident 2, rule change: The agent sent personal data to an external translation service. I would replace http_post(*) with http_post(https://erp.steppefreight.example/*). This allows requests only to the internal ERP.

### 2c. Memo to the chief financial officer (at most 250 words)
There were two security problems during the night.

Incident 1: An untrusted instruction inside invoice-8311 manipulated the agent into emailing suppliers/bank_accounts.csv to finance@steppefreight.pay-check.example, an external look-alike domain. The harness allowed this because send_email(*) accepts any destination. The 490000 KZT payment was not automatically approved, but it should remain on hold until the supplier's bank details are independently verified.

Incident 2: The agent sent a person's name and IIN to api.quick-translate.example. The IIN is personal data covered by Law No. 94-V. The processing country, data storage location, subprocessors, and retention period are unknown. Legal should review the service before further use.

I recommend: 
Allow emails only to company addresses.
Allow HTTP requests only to the internal ERP.
Block external requests if they contain personal IIN data, including attachments.
Check the logs for blocked requests.

Asking for approval for every action would slow down the work. People may also approve requests without checking them carefully.

One risk remains: malicious text in an invoice may still influence an allowed action, such as submitting an incorrect answer.

## Part 3: Explain your own numbers

### Q1

Number: 3.91
Why (at most 40 words): The high-cost model costs about 3.91 times more per correct answer. Its accuracy is only slightly better. The extra cost may not be worth it.

### Q2

Number: 11800 tokens saved
Why (at most 40 words): Loading every skill uses many tokens. The agent only needs the skills required for its task. This saves tokens, time, and context space.

### Q3

Number: 900.175
Why (at most 40 words): When gamma equals zero, the agent only considers the immediate reward. It may ignore future problems and long-term results.

### Q4

Number: Fast behavior - Correct: 246 Wrong: 54 Total reward: -220800 KZT, Careful behavior - Correct: 118.8 Wrong: 1.2 Total reward: +17760 KZT
Why (at most 40 words): The careful behavior is better because it gives a positive reward and makes fewer mistakes. However, the agent may try to avoid difficult invoices or close only easy ones to get a better score.

### Q5

Number: States = 35280 Actions = 3 Total entries = 105840
Why (at most 40 words): A function approximator needs less memory and can work with similar states. However, it may make mistakes in rare situations. It can also be harder to check and understand.
