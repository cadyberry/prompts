# Letter / Email Writer

**Use when:** You need to write a formal or semi-formal letter and don't want it to sound like a template.

**Why it saves tokens:** Gives the model everything it needs in one shot — no back-and-forth to dial in tone.

---

```
Write a [type: email / cover letter / complaint letter / thank you note / follow-up / other] from me to [recipient].

Context:
- My name: [name]
- My relationship to them: [e.g. job applicant, customer, colleague]
- The situation: [2–3 sentences of background]
- What I want them to do or know: [the actual point]
- Tone: [professional / warm / firm / urgent / casual]
- Length: [short / medium / one page max]

Do not use these phrases: "I hope this finds you well", "please don't hesitate", "I wanted to reach out", "as per my last email", "touch base".

Output the letter only. No subject line unless I asked for an email.
```

---

**Variant — rewrite a letter I already drafted:**

```
Rewrite this letter. Keep my meaning exactly.
Make it [more direct / warmer / more formal / shorter / stronger].
Do not add filler phrases. Output the letter only.

[paste letter]
```
