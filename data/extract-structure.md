# Extract Structure from Messy Text

**Use when:** You have unstructured text (emails, notes, PDFs, scraped HTML) and need it as clean data.

**Why it saves tokens:** One-shot instruction that skips back-and-forth clarification.

---

```
Extract structured data from the text below.

Output as JSON. Use snake_case keys. If a field is missing, use null — do not omit the key.

Fields to extract:
[list your fields, e.g. "name, email, date, amount, status"]

Rules:
- Normalize dates to ISO 8601 (YYYY-MM-DD)
- Normalize currency to a plain number (no symbols)
- If a field appears multiple times, return an array
- Do not infer or guess — only extract what is explicitly stated

Text:
[paste text]
```

---

**Variant — unknown structure:**

If you don't know what fields exist yet, use this first pass:

```
Read this text and tell me what structured data it contains.
List the fields you can see and a sample value for each.
Do not extract everything yet — just inventory what's there.

[paste text]
```
