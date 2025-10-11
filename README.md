
# 🤯HellaSwagUltra
[![Dataset Access](https://img.shields.io/badge/🤗%20Dataset%20Access%20-hellaswagultra-blue.svg)](https://huggingface.co/datasets/hellaswagultra/hellaswagultra)


## 📘 Overview

**HellaSwagUltra** is a large-scale **multilingual commonsense reasoning benchmark** that covers **60+ languages** and contains over **160k+ test instances**, grounded in **local cultural knowledge**.  
It aims to address the saturation of existing commonsense benchmarks (e.g., HellaSwag, StoryCloze) and the lack of culturally diverse, multilingual evaluation datasets.

Unlike conventional reasoning tests, HellaSwagUltra **embeds two implicit commonsense or local-knowledge facts** in each story context. Each answer choice subtly reflects whether these pieces of commonsense are violated, requiring models to reason about nuanced plausibility differences rather than simply follow instructions.



## ✨ Key Features

- 🌍 **Multilingual coverage** across **61 languages**, spanning diverse language families and cultural contexts.  
- 🧠 **Implicit commonsense embedding:** Each instance involves two distinct, implicitly embedded commonsense facts.  
- 🔁 **Fully automated construction pipeline**, including knowledge extraction, structured commonsense generation, and story rollout.  
- 🧩 **Local cultural grounding:** ~50% of samples contain clear language-specific or cultural elements, and ~30% require local commonsense for correct reasoning.  
- 🧑‍🏫 **Human-verified subset:** *HellaSwagUltra-Gold* — expert-validated data for high-stakes evaluation.  
- 📈 **Challenging yet stable difficulty design**, avoiding saturation for strong models and collapse for smaller ones.

---

## 🏗️ Construction Pipeline

The data construction process consists of three major stages:

1. **Knowledge Extraction**  
   - Filter local Wikidata entities using heuristic and LLM-based criteria.  
   - Select culturally relevant pages (~1,000 per language).

2. **Structured Commonsense Generation**  
   - Generate structured items with fields: `description`, `premise`, `consequence`, and `confliction`.  
   - Enforce logical independence and validate quality using an LLM-based 10-rule checklist.

3. **Test Rollout**  
   - Design natural story schemas integrating multiple commonsense items.  
   - Generate narrative contexts and plausible distractors.  
   - Apply human verification and local cultural annotation (`Local Background`, `Local Commonsense`).

---

## 📊 Dataset Statistics

| Split | Total Samples | Verified | Local Background | Local Commonsense |
|:------|---------------:|----------:|------------------:|-------------------:|
| **ALL** | 163138 | 2926 | 112784 | 77713 |
| *VERIFIED* |
| **EN** | 2943 | 766 | 699 | 558 |
| **DE** | 2863 | 605 | 1095 | 1128 |
| **AR** | 2820 | 652 | 1561 | 1235 |
| **FR** | 2816 | 568 | 1115 | 1119 |
| **ID** | 2946 | 335 | 2274 | 1417 |

*Ongoing updates ...*

## ⚙️ Evaluation Protocol
**Task:** Select the most plausible continuation of a given context (NLI-style multiple choice).  

Datasets follows the naming format:

`{dataset}_{mode}_{lang}`

where:

- **`dataset`** ∈ {`hellaswaggold`, `hellaswagultra`}
- **`mode`** specifies the evaluation variant:
  - `en_template` — English instruction prompt with localized content.
  - `local_template` — Fully localized prompt and content in the target language.
  - `[en|local]_template_cot` — CoT prompt.
  - `lighteval` — Reformatted for cloze-style evaluation harnesses.


- **Format:**  
  - *Base models*: Cloze format (`lighteval` mode) — select the option with the lowest perplexity.  
  - *Instruction-tuned models*: Using `template` modes — assessing the model’s authentic question-answering capability.
- **Metric:** Accuracy / Exact Match (EM).

