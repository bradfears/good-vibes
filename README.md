# Good Vibes
## Tutorials and prompt packs for creating disposable apps using vibe coding techniques.

---

# 🧪 Disposable Research Prompt Pack

**A reusable prompt scaffold for building fast, throwaway research apps using vibe coding techniques.**

This prompt pack is designed for **researchers, analysts, and instructors** who want to prototype short-lived tools that clarify thinking, surface assumptions, and reduce friction—*without* building production systems.

> ⚠️ These prompts are designed to **support reasoning**, not replace scientific judgment.

---

## 🎯 Design Philosophy

* **Disposable by default** – build it, use it, discard it
* **Thinking > answers** – prompts emphasize critique and structure
* **No persistence required** – no databases, auth, or long-term state
* **Safe for research contexts** – bias checks and uncertainty are explicit

This pack works equally well in:

* Chat-based tools
* Vibe-coded UIs
* Notebook experiments
* One-off internal web apps

---

## 🧱 Prompt Assembly Pattern (Core Concept)

All prompts in this pack follow the same structure:

```text
ROLE:
[who the model is pretending to be]

CONTEXT:
[normalized research input]

TASK:
[what the model should do]

CONSTRAINTS:
[what the model must NOT do]
```

Teach this pattern once—reuse it everywhere.

---

## 📦 What’s Included

### 1. Role Framing Prompts

Establish how the model should *think*.

```text
You are a skeptical peer reviewer in this field.
Your job is to identify weaknesses, ambiguities, and missing details.
```

```text
You are a research assistant focused on clarity, not creativity.
Do not invent information.
```

---

### 2. Input Normalization Prompts

Turn messy inputs into structured context.

```text
Normalize the following input into:
- Objective
- Data
- Method
- Assumptions
- Known limitations
```

```text
List all variables mentioned or implied in this input.
```

---

### 3. Question Decomposition Prompts

Break vague goals into testable parts.

```text
Decompose this research goal into specific, testable questions.
Label each as empirical or conceptual.
```

```text
What questions must be answered before this claim is defensible?
```

---

### 4. Bias & Assumption Checks

Build trust and academic rigor.

```text
Identify assumptions embedded in this analysis.
```

```text
List potential sources of bias in data collection, sampling, or framing.
```

```text
What populations or contexts might this fail to generalize to?
```

---

### 5. Falsification & Counterfactual Prompts

Strengthen conclusions early.

```text
What result would most strongly contradict this conclusion?
```

```text
What alternative explanations remain plausible?
```

```text
What additional data would materially weaken this claim?
```

---

### 6. Output Discipline Prompts

Prevent overreach and hallucination.

```text
If information is missing or uncertain, state that explicitly.
Do not speculate beyond the provided context.
```

```text
Use bullet points.
Limit each point to no more than 3 sentences.
```

---

### 7. Translation Prompts (Optional)

Adapt research for different audiences.

```text
Explain this finding to a non-technical colleague.
```

```text
Rewrite this for a grant reviewer outside the field.
```

```text
Summarize this for a single presentation slide.
```

---

## 🛠️ How to Use This Pack

1. Pick **one role**
2. Normalize the input
3. Ask **one focused task**
4. Apply strict constraints
5. Review output critically
6. Discard the app when it’s done its job

> If you feel tempted to add authentication or persistence, stop—you’ve gone too far.

---

## 🧠 Teaching Tip

When introducing this pack, say this explicitly:

> “If the app survives longer than the research question, it’s no longer disposable.”

This keeps students and researchers aligned with the goal.

---

## 🚫 What This Pack Is NOT

* ❌ A production AI framework
* ❌ A replacement for peer review
* ❌ A data validation or compliance tool
* ❌ A source of ground truth

---

## 📄 License & Use

Use freely for:

* Research prototyping
* Teaching workshops
* Internal tools
* Methodological exploration

Attribution appreciated but not required.

---

## ✨ Next Steps (Optional)

* Add a `prompts/` folder with one file per category
* Create a simple UI with role + task dropdowns
* Timebox builds to **≤ 60 minutes**

---

If you want, I can:

* Convert this into a **1-page PDF handout**
* Add **example disposable apps** that reference this pack
* Create a **workshop agenda** that uses this README as the backbone

This is exactly the right level of ambition.
