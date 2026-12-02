# T00 · Answers

**Name: Lee Ding Kang
**Student ID: QIU-202504-008058
**Course code: BCS2143

## Question 1 · Environment check

```text
Python 3.14.10
numpy       2.5.5
pandas      3.1.2
matplotlib  3.11.2
seaborn     0.13.2
sklearn     1.9.1
dotenv      installed

AI laboratory environment is ready.
```

## Question 2 · Check results

```text
(paste the output of check_agent.py here)
PASS  percept=('A', 'Dirty')  expected='Suck'  got='Suck'
PASS  percept=('A', 'Clean')  expected='Right'  got='Right'
PASS  percept=('B', 'Dirty')  expected='Suck'  got='Suck'
PASS  percept=('B', 'Clean')  expected='Left'  got='Left'

4 of 4 checks passed.
```

## Question 3 · Explain it

1. Why is this a simple reflex agent and not a model-based agent?

   This is a simple reflex agent because it makes decisions based only on its current location and status using condition-action rules. It does not remember its previous actions.

2. A situation where the agent behaves badly, and the extra information that would fix it:

   One limitation is that the agent does not know whether the other location is clean or dirty. It may keep moving between locations even when both locations are clean. To overcome this limitation, the agent needs an internal memory to remember the status of both locations.

---

## AI use declaration

Tick one and describe briefly. Be honest: using AI is allowed, hiding it is not.

- [ ] I did not use any AI tool for this tutorial.
- [X] I used GitHub Copilot or another AI tool, as described below.

| Question | Tool | What I asked or accepted | What I changed or checked myself |
|---|---|---|---|
| Q1 | GitHub Copilot and ChatGPT | Help with Python environment setup. | Ran the environment check. |
| Q2 | ChatGPT | Help with the reflex vacuum agent code. | Ran the test and confirmed all 4 checks passed. |
| Q3 | ChatGPT | Help explaining the agent and its limitation. | Reviewed the explanation. |
