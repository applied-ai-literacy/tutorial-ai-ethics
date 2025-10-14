# 🧭 Responsible AI in Scholarship  
**Repository:** `tutorial-ai-ethics`  
**Version:** v1.0 | **License:** MIT | **Level:** Foundations  
**Accessibility:** All tutorials follow WCAG 2.1 AA and plain-language readability standards.  

Artificial intelligence is now deeply embedded in scholarly work — from analyzing texts to writing drafts and managing data. Yet, every powerful tool carries ethical responsibility. This tutorial helps scholars, educators, and students understand how to use AI responsibly in academic contexts. We’ll explore what “responsible AI” actually means for research integrity, consent, and transparency — and how to apply these principles when using Microsoft Copilot and the Azure AI Studio Responsible AI Dashboard.  

AI isn’t just a technical system; it’s a social one. When we use AI to interpret sources, summarize arguments, or generate prose, we participate in shaping knowledge. By the end of this tutorial, you’ll be ready to identify potential bias, assess data provenance, and craft an ethical-use statement that makes your own AI practices explicit, transparent, and accountable.  

---

## What You’ll Learn
- Identify bias, consent, and transparency issues in AI-assisted scholarship.  
- Use Microsoft Copilot and Azure AI Studio to evaluate outputs for fairness and reliability.  
- Draft an ethical-use statement defining responsible boundaries for AI in your research and teaching.  

---

## Prerequisites
- A Microsoft account (free)  
- Access to **[Microsoft Copilot](https://copilot.microsoft.com/)**  
- An **[Azure AI Studio](https://ai.azure.com/)** account (free edu-tier available)  

---

## 1. Explore What “Responsible AI” Means  

**What:** Read Microsoft’s [Responsible AI Principles](https://learn.microsoft.com/azure/ai/responsible-ai/responsible-ai-principles) and the [Responsible AI Dashboard overview](https://learn.microsoft.com/azure/machine-learning/how-to-responsible-ai-dashboard).  

**Why:** These frameworks define fairness, reliability, inclusiveness, transparency, privacy, and accountability — the pillars that inform every ethical-AI decision in research contexts.  

**Validate:** You can summarize each principle in your own words and relate it to an academic example (e.g., fairness = representative datasets in historical archives).  

---

## 2. Identify Bias in AI Outputs  

**What:** Open Microsoft Copilot and ask it to summarize a short passage from an academic source (choose any public-domain text).  

**Why:** Summarization often exposes latent bias — word choice, tone, or omission can reflect model training data.  

**Validate:** Compare Copilot’s summary to the original. Note any shifts in emphasis or framing that could affect interpretation or scholarly argument.  

---

## 3. Examine Data Provenance Using Azure AI Studio  

**What:** In **Azure AI Studio**, navigate to the **Responsible AI Dashboard** → **Data Explorer**. Upload or connect a small dataset (e.g., 50 rows of author information, publication dates, and topics).  

**Why:** The Data Explorer visualizes imbalance, missing values, and variable correlations — key factors that influence fairness and reproducibility.  

**Validate:** You can identify at least one potential issue (e.g., overrepresentation of one region or gender) and describe how it might bias your AI model or analysis.  

---

## 4. Evaluate Model Performance for Fairness  

**What:** Use the **Fairness** tab in the Responsible AI Dashboard to review model predictions across subgroups.  

**Why:** Academic analyses using AI (topic modeling, grading, recommendations) can inadvertently favor certain categories. This step teaches you to detect and mitigate that.  

**Validate:** Record any differences in accuracy or outcomes among subgroups; describe how you would address these disparities (e.g., balance dataset, adjust weighting).  

---

## 5. Assess Consent and Transparency  

**What:** Draft a short paragraph explaining how you obtained, processed, or generated the data or text your AI used.  

**Why:** Consent and transparency are integral to academic integrity. Scholars must disclose AI assistance and respect data ownership and privacy.  

**Validate:** Your statement clearly identifies the dataset or source, indicates permissions or licenses, and notes whether AI generated or modified content.  

---

## 6. Draft Your Ethical-Use Statement  

**What:** Write a 150–200-word “Ethical Use of AI in Scholarship” statement.  

**Why:** Articulating your principles establishes transparency and models responsible practice for students and peers.  

**Validate:** Your statement addresses bias, consent, provenance, and accessibility, and explicitly defines how you will and will not use AI tools in your academic work. Save it to `/deliverables/REFLECTION.md`.  

---

## 7. Validate and Troubleshoot  

**Quick Checks**  
✅ Can you explain bias, consent, and provenance in plain language?  
✅ Did you detect at least one concrete issue in your data or output?  
✅ Does your ethical-use statement specify both permissions and limits?  

**Common Fixes**  
1. **Problem:** Dashboard metrics are unclear.  
 **Fix:** Revisit Microsoft’s [Responsible AI Dashboard documentation](https://learn.microsoft.com/azure/machine-learning/how-to-responsible-ai-dashboard).  
2. **Problem:** Dataset won’t upload.  
 **Fix:** Convert to CSV < 5 MB or sample 50 rows.  
3. **Problem:** Ethical-use statement feels vague.  
 **Fix:** Add examples of specific AI tasks (e.g., “I use Copilot for grammar refinement, not idea generation”).  

---

## Responsible AI Checklist  

| Principle | Key Question | Example Action |
|------------|--------------|----------------|
| **Bias** | Could the output favor a particular group or viewpoint? | Test across demographic or topical subgroups. |
| **Consent** | Do you have permission to use the data or text? | Verify licensing, attribution, and privacy terms. |
| **Provenance** | Do you know where your data or model came from? | Document sources and model version numbers. |
| **Accessibility** | Can all audiences engage with your outputs? | Provide alt-text, captions, and plain-language summaries. |
| **Contextual Risk** | Could this use cause reputational or ethical harm? | Include mitigation notes in your reflection. |

---

## Deliverable Checklist
- [ ] `/deliverables/REFLECTION.md` — Ethical-Use Statement  
- [ ] Screenshots of Responsible AI Dashboard results (optional)  
- [ ] Notes on bias or consent findings  

---

## Citation & License
APA Style:  
Watrall, E. (2025). *Responsible AI in Scholarship* (v1.0) [GitHub repository]. Applied AI Literacy in the Humanities & Social Sciences — Global Pilot. MIT License.  

BibTeX:  
```bibtex
@misc{watrall2025responsibleai,
  author = {Ethan Watrall},
  title = {Responsible AI in Scholarship},
  year = {2025},
  version = {1.0},
  howpublished = {GitHub repository},
  license = {MIT},
  url = {https://github.com/watrall/tutorial-ai-ethics}
}
