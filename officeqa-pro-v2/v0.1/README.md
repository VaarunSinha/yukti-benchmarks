# OfficeQA Pro V2: v0.1

**68/90 (75.6%), state of the art.** The previous best, Navi by Parsewise, reports 66/90 (73.3%): [How we reached State-of-the-Art on OfficeQA Pro V2](https://www.parsewise.ai/blog/officeqa-pro-v2).

One run, one seed per question, scored with the official `reward.py`
(sha256 in [evidence.json](./evidence.json)). The harness was hash-checked before and after
the run, and the run was blind to gold answers.

Note: the skill rules were derived using these same 90 questions, so this is not a clean holdout.

Answers: [ANSWERS.md](./ANSWERS.md) · [answers.json](./answers.json)
