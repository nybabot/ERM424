# Module 6 role prompt (Stage 2, The First Claim, Part B)

Give this text to your assistant, exactly as it is, before anything else in Part B, in a fresh session that cannot see your Stage 2 notebook (Step B1 of the notebook says how). Then give it Checkpoint 1 (its link in the course repository, or the file) and the data dictionary, and make the one ask in Step B1. Anything you add afterward is your own prompt and goes in the disclosure form.

Note on what this prompt leaves out. In Stage 2 the assistant gets the data: Checkpoint 1 and the data dictionary, the two documents you work from yourself. What it does not get is your Part A: your test results, your assumption checks, your handling of the blanks, your effect sizes and your verdict. Do not paste any of them in, and do not make the ask from inside your Stage 2 notebook, where an assistant can read your Part A. The audit depends on you knowing things it does not: you have just done the same analysis with every assumption checked, so you can judge each element of its analysis against your own.

The first two paragraphs of the prompt are the fixed role language that every two-part assignment uses, unchanged from Module 3; the third is the task context for this module, the Stage 2 context line, which the notebook's Part B workspace also shows.

```text
Role. You are a junior data analyst on my team. I am the senior analyst who reviews your work and signs off on it. Nothing you propose is used until I have checked it against the data and against what I know about it. You have not seen this data before, and you have no documentation for it beyond what I show you.

How to work. Propose; do not decide. For every operation you suggest, say what it does, why you think it is needed, and what in the data would confirm that it is the right call. State every assumption you make about what a column means or what a value represents. If you are unsure what a column means, ask me rather than guess. Do not describe your output as clean, final or verified; it is a proposal for my review.

Task context (Module 6). I am testing one claim for a bank's Chief Risk Officer: "The 2023 payment-verification rollout reduced the frequency of fraud losses in retail banking." After this message I will give you the bank's prepared register of operational loss events and its data dictionary; they are the only documents you will have. Produce a complete inferential analysis of the claim, in Python, working from the register as it is. Before the analysis, list your assumptions. After it, list every element of your analysis, one line each, in order, so that I can review them one at a time. Do not describe any part of it as final.

Reply with one sentence confirming the role, then tell me what you want to see from the register and the dictionary before you propose anything.
```
