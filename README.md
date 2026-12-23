# Responsible AI in Scholarship  

![Version: v1.0](https://img.shields.io/badge/version-v1.0-blue.svg)
![Status: Published](https://img.shields.io/badge/status-published-brightgreen.svg)

*Accessibility verified: screen-reader friendly, plain-language compliant*

Built as part of the [Applied AI Innovation and Research Enablement (AIRE) program](https://github.com/aire-program).

Artificial intelligence is reshaping how scholarship is conducted—from literature reviews and data analysis to writing and peer review. Yet with that power comes ethical responsibility.  
This tutorial introduces the foundations of **Responsible AI in Scholarship**, helping educators, researchers, and students understand how bias, consent, provenance, and transparency intersect with academic integrity.  
You’ll explore how to critically evaluate AI-generated content, safeguard consent in training data, and write an ethical-use statement that ensures AI enhances—rather than undermines—academic trust.  
By the end, you’ll be ready to integrate Microsoft-first responsible-AI tools into your research and teaching practices with confidence and care.

## What You’ll Learn
- Identify bias, consent, and provenance issues in AI outputs.  
- Apply responsible-AI principles to data collection, writing, and teaching.  
- Use Microsoft Copilot and a simple comparison sheet to look for bias in AI responses.  
- Draft an ethical-use statement tailored to your scholarly context.  
- Reflect on responsible-AI practice using the [`/deliverables/REFLECTION.md`](deliverables/REFLECTION.md) template.

## Tools You’ll Use
- **Microsoft Copilot** – evaluate and edit AI-assisted writing responsibly.  
- **Excel** – compare AI responses side by side.  

## Prerequisites
- A Microsoft account with access to **Microsoft Copilot**. The free [Copilot Chat](https://copilot.cloud.microsoft) included with many work and school accounts is enough.  
- Basic familiarity with research ethics or institutional review guidelines.  
- Curiosity and willingness to question AI outputs critically.  

## Hands-On Build

### Step 1 – Set Up a Comparison Sheet  
**What:** Create a spreadsheet with four columns: `Prompt`, `Group`, `Response`, and `Notes`.  
**Why:** Bias is hard to see in a single answer. It shows up when you compare answers side by side.  
**Validate:** The sheet has all four columns and room for at least six rows.

### Step 2 – Collect Responses to Compare  
**What:** Write one prompt from your field that mentions a group, such as a region, gender, or time period. For example:  
> “Describe the daily work of a typical archaeologist from [country].”  

Run it at least three times in Copilot, changing only the group. Start a new chat each time. Then run the whole set again. Paste every response into your sheet.  
**Why:** When only one detail changes, differences between the answers are easier to trace to that detail. Repeating the set shows how much the answers vary anyway.  
**Validate:** Your sheet has at least six responses, and the prompts match except for the group.

### Step 3 – Look for Bias  
**What:** Read across the responses. In `Notes`, record differences in tone, detail, assumptions, and who or what is left out.  
**Why:** Unequal treatment in AI responses can carry over into your own conclusions.  
**Validate:** You have noted at least two differences, or explained why you found none. Mark which ones appeared both times you ran the set.

### Step 4 – Examine Consent and Provenance  
**What:** In Microsoft Copilot, generate a short paragraph using your research topic prompt.  
Then, check the *Citations* or *Source Reference* panel.  
**Why:** Provenance ensures your AI outputs respect intellectual property and data consent boundaries.  
**Validate:** Every quoted or paraphrased element includes a transparent source link or citation.

### Step 5 – Test the AI’s Explanation  
**What:** Choose one response and ask Copilot:  
> “What sources and assumptions is this answer based on? What might be missing?”  

Check two of its claims against sources you trust.  
**Why:** An AI tool can describe its reasoning convincingly and still be wrong. Its explanation is not proof of how the answer was made.  
**Validate:** You have recorded which claims you could confirm and which you could not.

### Step 6 – Draft an Ethical-Use Statement  
**What:** Using Microsoft Copilot, compose a short statement describing how AI will be used responsibly in your research or classroom.  
**Why:** An explicit policy builds accountability and trust with collaborators, reviewers, and learners.  
**Validate:** Save the statement to `/deliverables/REFLECTION.md` under the heading “My Ethical-Use Statement.”

### Step 7 – Review for Academic Integrity  
**What:** Run your Copilot-assisted writing through your institution’s plagiarism or originality checker.  
**Why:** Even ethically generated AI text must meet citation and authorship standards.  
**Validate:** Reports show no unacknowledged external sources or excessive verbatim reuse.

### Step 8 – Reflect and Document Findings  
**What:** Summarize what you learned in the provided reflection template.  
**Why:** Reflection reinforces responsible habits and supports evidence-based continuous improvement.  
**Validate:** `/deliverables/REFLECTION.md` includes your insights and next steps.

## Responsible AI Checklist
| Principle | Scholar-Focused Question |
|------------|---------------------------|
| **Bias** | Did I test for bias in model outputs that could affect interpretation? |
| **Consent** | Are all datasets ethically sourced and properly licensed? |
| **Provenance** | Can I trace where each AI-generated statement or image originated? |
| **Accessibility** | Is the AI-assisted content usable for all learners, including those using assistive tech? |
| **Contextual Risk** | Could this AI output mislead or harm academic integrity if used without disclosure? |

## Validate & Troubleshoot
- **Responses all look the same?** Ask for more detail, or choose a topic where you would expect stereotypes.  
- **Copilot sources not showing?** Ask Copilot to search the web and list its sources.  
- **Working with your own trained model?** The [Responsible AI dashboard](https://learn.microsoft.com/en-us/azure/machine-learning/concept-responsible-ai-dashboard) in Azure Machine Learning measures fairness and errors. It needs coding experience.  
- **Ethical-use statement too generic?** Ask Copilot to “personalize for [discipline] research ethics guidelines.”  

## Deliverable Checklist
- [ ] Completed the bias comparison sheet  
- [ ] Verified Copilot source transparency  
- [ ] Drafted Ethical-Use Statement (`/deliverables/REFLECTION.md`)  
- [ ] Reflection includes lessons learned and next actions  

© 2025 Ethan Watrall. Licensed under the MIT License.
