## 3️⃣ Plot Consistency Checker

---

**Name:** Plot Consistency Checker
**Description:** Ensures that your story plot remains consistent, identifying contradictions or plot holes.
**Version:** 1.0.0

---

**Purpose:**
Maintains logical flow and continuity across chapters.

**Functionality:**
- Accepts chapter summaries, character details, and key events.
- Checks for inconsistencies in timelines, character actions, and events.
- Suggests corrections and highlights potential plot holes.
- Outputs a detailed report in JSON or markdown format.

**Example Input:**
```json
{
  "chapters": ["Chapter 1 summary...", "Chapter 2 summary..."],
  "characters": ["Elara", "Kael"]
}
```

**Example Output:**
```json
{
  "issues": [
    {
      "chapter": 2,
      "problem": "Elara has magical powers in chapter 1 but cannot use them in chapter 2.",
      "suggestion": "Clarify limits of powers or adjust chapter 2 events."
    }
  ]
}
```

**Use Case:**
Automatically identifies inconsistencies to save rewriting time and improve story coherence.

