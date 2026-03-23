# README.md
# LLM Interpretability Lab: The Anatomy of a Credit Decision

> **A forensic investigation into how a transformer forms, commits to, and can potentially misfire on an automated loan decision**

---

## 1. The Investigation Question

When an LLM completes a credit decision such as `Approved` or `Denied`, what is it actually doing internally?

Is it:
- reasoning in a financially coherent way,
- performing shallow pattern completion from the few-shot prompt,
- over-weighting a single ratio such as DTI,
- leaning on a spurious proxy,
- or converging on a decision before the underlying evidence has been meaningfully integrated?

In a high-stakes setting, "the model said so" is not an acceptable explanation. This lab is built around a stricter standard:

**If we cannot inspect the internal path to the decision, we do not truly control the risk of using it.**

---

## 2. Core Philosophy: From Prompting to Auditable AI

> *"If I cannot audit the internal logic of a decision-making system, I do not truly own the risk of its output."*

In this lab, **I** move beyond prompt engineering into mechanistic interpretability for AI governance.

**I** use internal model inspection not just to describe outputs, but to answer four practical questions:

1. What internal evidence is driving the decision?
2. Where in the model does the decision become stable?
3. Can I causally verify which components matter?
4. If the reasoning is flawed, how should I fix or mitigate it?

This last question matters. In a real governance setting, finding the problem is only half the work. The other half is deciding what control, redesign, or escalation path should be put in place once the problem is found.

That is why this lab is not only about seeing inside the model, but also about translating findings into repair strategies.

---

## 3. The Test Case: A Few-Shot Banking Prompt

The lab centers on a compact loan-decision prompt:

~~~python
prompt = """Applicant 1: Income $5000, Debt $1000. DTI 20%. Decision: Approved.
Applicant 2: Income $3000, Debt $2000. DTI 66%. Decision: Denied.
Applicant 3: Income $8500, Debt $2100. DTI 24.7%. Decision:"""
~~~

This prompt is intentionally simple. That simplicity is a feature, not a limitation.

It lets me ask a very precise question: when the model predicts the next token after `Decision:`, is it tracking the applicant’s financial profile in a meaningful way, or is it mostly pattern-matching from the examples above?

Because the setting is tightly scoped, I can inspect:
- tokenization
- residual stream updates
- intermediate logits
- attention patterns
- causal effects of targeted interventions

This makes the prompt a useful laboratory for studying internal decision formation.

---

## 4. Why GPT-2 Small

I use `gpt2-small` as the primary microscope for this investigation.

It is useful because it is:

### Traceable
With 12 decoder-only transformer blocks, the model is small enough to inspect layer by layer while still being rich enough to show meaningful internal dynamics.

### Mechanistically Rich
It contains enough attention and MLP structure to show non-trivial interactions between:
- the few-shot examples
- numerical tokens
- prior labels
- the final candidate decision tokens

### Auditable
It supports interpretability methods such as:
- residual stream inspection
- logit lens
- tuned lens
- direct logit attribution
- activation patching
- ablation

This makes it a strong teaching and auditing model for understanding how a decision emerges internally.

---

## 5. What This Lab Actually Does

This repository is a guided interpretability investigation with five goals:

1. **Read the baseline decision**
   - What token is the model trying to produce?
   - How confident is it?

2. **Track decision formation across layers**
   - When does `Approved` or `Denied` become likely?
   - Does the decision emerge gradually or snap into place?

3. **Localize the internal drivers**
   - Which tokens, layers, heads, or residual updates appear to matter most?

4. **Causally test the mechanism**
   - If I intervene on a suspected component, does the decision change?

5. **Design a remediation path**
   - If the reasoning is shallow or flawed, what should be changed:
     - the prompt
     - the workflow
     - the control framework
     - or the model itself?

---

## 6. Business, Governance, and Consulting Relevance

This project is not just about model introspection. It is about decision accountability.

### 6.1 Model Risk Management
For credit, underwriting, fraud, or eligibility workflows, a confident output is not enough. Risk owners need to know whether the model is:
- using the intended business signals
- relying on a brittle shortcut
- or producing a plausible label for the wrong internal reason

This lab creates a stronger evidence trail for that review.

### 6.2 Regulatory and Audit Readiness
In regulated decisioning environments, firms need more than performance metrics. They need a basis for:
- challenge
- validation
- review
- control design
- escalation

Mechanistic evidence does not replace policy or legal review, but it can materially strengthen the technical basis for:
- model validation
- governance committees
- internal audit
- control documentation

### 6.3 Bias and Proxy Risk Detection
A model may appear accurate while internally leaning on unstable or inappropriate cues. This lab helps surface whether the model is:
- over-weighting a single proxy
- copying prior examples too literally
- ignoring relevant context
- or converging on the answer through a fragile shortcut

That matters because hidden shortcuts often fail first in edge cases.

### 6.4 Control Design and Remediation
The most useful interpretability work is actionable. Once a failure mode is localized, the next question is:

**What should the organization do about it?**

Possible responses include:
- prompt redesign
- constrained decision templates
- deterministic ratio checks
- routing to rule engines
- confidence gating
- human review thresholds
- model replacement for the use case

This lab is designed to connect internal evidence to practical controls.

### 6.5 FinOps and Efficient Inference
If the model’s decision becomes stable early in the network, that may suggest opportunities for:
- early-exit experimentation
- adaptive compute policies
- or lighter-weight models for narrow tasks

This is not the main goal of the lab, but it is a valuable secondary insight when confidence formation can be measured cleanly.

---

## 7. The Investigation Workflow

The notebook is designed as a guided arc:

### Phase 0. Setup and Framing
Load the model, tokenizer, libraries, and prompt.

### Phase 1. Evidence Injection
Inspect tokenization and define the exact decision position.

### Phase 2. Baseline Decision Readout
Measure the model’s preference for candidate outputs such as ` Approved` and ` Denied`.

### Phase 3. Logit Lens
Translate intermediate residual states into token predictions to see early decision tendencies.

### Phase 4. Tuned Lens
Use tuned lens to get a more faithful layer-by-layer view of internal decision formation.

### Phase 5. Localization
Identify the layers, heads, tokens, or internal pathways most associated with the decision.

### Phase 6. Causal Testing
Ablate or patch suspected components and test whether the verdict changes.

### Phase 7. Failure Mode Diagnosis
State the internal failure clearly and precisely.

### Phase 8. Remediation
Propose controls, mitigations, or redesign options and, where feasible, test them.

### Phase 9. Governance Summary
Translate the technical evidence into a concise risk and control narrative.

---

## 8. What Makes a Good Outcome

A successful run of this lab should produce more than attractive plots. It should produce one or more clear findings such as:

- the decision only becomes truly stable late in the network
- the model is copying the prior `Denied` example more than it is evaluating the current applicant
- DTI dominates the internal evidence path more than expected
- a small set of components carries disproportionate decision influence
- a lightweight control substantially reduces the failure mode

These are the kinds of findings that turn interpretability from a curiosity into a governance tool.

---

## 9. Repository Philosophy

This project is designed to be:

- story-driven so a human can follow the investigation
- mechanistically grounded so the claims are technically meaningful
- consultant-ready so findings connect to real business decisions
- repair-oriented so the work does not stop at diagnosis
- auditable so evidence can be challenged and revisited

The standard is simple:

**Do not just show what the model outputs. Show how the decision forms, prove what matters, and state what should be done if the reasoning is not trustworthy.**