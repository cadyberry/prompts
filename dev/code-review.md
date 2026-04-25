# Code Review

**Use when:** You want a focused code review without burning tokens on obvious stuff.

**Why it saves tokens:** Tells the model exactly what to skip so it doesn't explain `for` loops to you.

---

```
Review this code. Skip obvious style notes and beginner explanations.

Focus only on:
- Logic bugs or edge cases that will actually break in production
- Security issues (injection, auth, data exposure)
- Performance problems that matter at scale
- Anything that will confuse the next person who reads this

For each issue: file + line, what's wrong, one-line fix or direction.
If nothing is wrong, say so in one sentence.

[paste code]
```
