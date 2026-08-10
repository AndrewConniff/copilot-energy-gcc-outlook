# Demo Instructions - Copilot Energy GCC - Outlook

Classification: Public

This demo uses a fictional Microsoft Fake Company created for demonstration purposes. Any resemblance to real organizations, people, products, services, or data is coincidental. Do not use customer confidential information in this repository.

## How to use this document

This is the only runbook you need for the Outlook demo. Each step tells you which file to open, the exact prompt to use when Copilot is available, what result to expect, and what to say when you cannot show Copilot in GCC. You do not need a separate prompt file.

## Demo objective

Demonstrate Copilot-style email triage, thread summarization, and response drafting for energy operations communications.

## Required files

- Word source brief: `artifacts/work-documents/outlook-industry-brief.docx`
- Excel readiness workbook: `artifacts/work-documents/outlook-readiness-workbook.xlsx`
- PowerPoint briefing deck: `artifacts/work-documents/outlook-executive-briefing.pptx`

## GCC limitation

If Copilot is not available in the GCC tenant, do not click into or imply unavailable Copilot functionality. Use the included files and presenter PPTX to narrate what the Copilot-enabled commercial tenant experience would look like. Do not use web grounding, agents, researcher-style agents, YouTube, real customer data, or private tenant details.

## 60-minute run of show

| Time | Segment | What you do |
|---:|---|---|
| 0-5 | Set context | Explain fictional Contoso Energy Services scenario and GCC limitation. |
| 5-12 | Source file tour | Open the Word, Excel, and PowerPoint work documents. |
| 12-20 | Prompting pattern | Explain role, task, context, format, and review criteria. |
| 20-42 | Main demo workflow | Run or narrate the step-by-step prompts below. |
| 42-52 | Cross-app handoff | Show how output becomes a draft response, SOP, workbook insight, or slide outline. |
| 52-58 | Human review | Review accuracy, compliance, sensitivity, tone, and feature availability. |
| 58-60 | Close | Summarize adoption guidance and Q&A handoff. |

## Step-by-step demo with prompts

### Step 1: Set context

**Open this file:** `README.md and presenter PPTX`

**Prompt to use:**

```text
No prompt. Explain that the mailbox content is represented by fictional work artifacts and the Excel triage register.
```

**Expected result:** Audience understands this is not a live customer mailbox demo.

**Presenter note:** If Copilot is unavailable, read the prompt aloud, show the source file, and describe the expected output instead of demonstrating unavailable GCC functionality.

### Step 2: Open the source brief

**Open this file:** `artifacts/work-documents/outlook-industry-brief.docx`

**Prompt to use:**

```text
Summarize this stakeholder response brief as if it came from an operational email thread. Identify the ask, urgency, people or teams involved, open decisions, and suggested response tone.
```

**Expected result:** Thread-summary behavior is demonstrated without real email.

**Presenter note:** If Copilot is unavailable, read the prompt aloud, show the source file, and describe the expected output instead of demonstrating unavailable GCC functionality.

### Step 3: Open the triage register

**Open this file:** `artifacts/work-documents/outlook-readiness-workbook.xlsx`

**Prompt to use:**

```text
Prioritize these fictional energy operations messages. Group them into: respond today, delegate, monitor, and no action. Explain your rationale in one sentence per item.
```

**Expected result:** A practical Outlook triage workflow using safe sample data.

**Presenter note:** If Copilot is unavailable, read the prompt aloud, show the source file, and describe the expected output instead of demonstrating unavailable GCC functionality.

### Step 4: Draft a response

**Open this file:** `artifacts/work-documents/outlook-industry-brief.docx`

**Prompt to use:**

```text
Draft a concise professional reply to the operations team. Confirm receipt, summarize the decision needed, ask for missing details, and propose a next checkpoint. Do not invent facts.
```

**Expected result:** A reusable email drafting pattern with clear human review.

**Presenter note:** If Copilot is unavailable, read the prompt aloud, show the source file, and describe the expected output instead of demonstrating unavailable GCC functionality.

### Step 5: Create follow-up list

**Open this file:** `artifacts/work-documents/outlook-readiness-workbook.xlsx`

**Prompt to use:**

```text
Create a follow-up action list with owner, due date suggestion, risk level, and wording I can paste into an email.
```

**Expected result:** A follow-up table that shows productivity value.

**Presenter note:** If Copilot is unavailable, read the prompt aloud, show the source file, and describe the expected output instead of demonstrating unavailable GCC functionality.

### Step 6: Prepare leadership update

**Open this file:** `artifacts/work-documents/outlook-executive-briefing.pptx`

**Prompt to use:**

```text
Turn the email-thread summary into three bullets for a leadership update slide: current status, risk, and decision needed.
```

**Expected result:** Output bridges Outlook work into PowerPoint-ready content.

**Presenter note:** If Copilot is unavailable, read the prompt aloud, show the source file, and describe the expected output instead of demonstrating unavailable GCC functionality.

### Step 7: GCC fallback close

**Open this file:** `Presenter PPTX`

**Prompt to use:**

```text
No prompt. Say: If Outlook Copilot is unavailable here, this is the workflow I would show in a Copilot-enabled tenant: summarize thread, draft reply, and extract follow-ups.
```

**Expected result:** Presenter avoids clicking unavailable GCC capabilities.

**Presenter note:** If Copilot is unavailable, read the prompt aloud, show the source file, and describe the expected output instead of demonstrating unavailable GCC functionality.

## Final human-review checklist

Before sharing any generated output, verify:

- The output is grounded only in the provided files.
- No customer confidential data or real tenant details were introduced.
- Any assumption is marked `[VERIFY]`.
- The tone is appropriate for the audience.
- The feature shown or described is available in the tenant being used.

## Cleanup

Remove any non-public presenter files after delivery. Keep this repository public-safe.
