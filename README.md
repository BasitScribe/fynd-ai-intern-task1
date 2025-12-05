# ⭐ Fynd AI Intern – Task 1: Prompt Engineering & LLM Evaluation

This repository contains **Task 1** of the Fynd AI Internship Assessment.  
The objective is to evaluate how different prompting strategies affect the performance of an LLM on a text classification problem — predicting Yelp review star ratings (1 to 5).

Due to rate limitations of free-tier APIs, the experiment was run on a **sample of 15 reviews**, which is still sufficient for analyzing prompt behavior and performance differences.

---

## 🔍 Objective

We compared three prompting styles:

1. **V1 – Simple Prompt**  
2. **V2 – Strict JSON Prompt**  
3. **V3 – Few-Shot Prompt**

Each prompt was used to predict a rating for each review.  
We evaluated:

- **Prediction Accuracy**
- **JSON Validity Rate** (how often the model output valid JSON)

---

## 📊 Results Summary

| Prompt Version         | Accuracy | JSON Validity  |
|------------------------|----------|----------------|
| **V1 — Simple Prompt** | **0.857**| 0.933          |
| **V2 — Strict JSON**   | 0.733    | **1.000**      |
| **V3 — Few-Shot**      | 0.800    | **1.000**      |

---

## 🧠 Key Insights

### ✓ V1 (Simple Prompt)
- Highest accuracy (**85.7%**)
- Slightly lower JSON validity
- Best when raw accuracy is the priority

### ✓ V2 (Strict JSON Prompt)
- Perfect JSON structure (**100% validity**)
- Accuracy slightly reduced
- Ideal for pipeline automation

### ✓ V3 (Few-Shot Prompt)
- Balanced accuracy + perfect formatting
- More consistent outputs
- **Best overall for production-like workflows**

---

## 📝 Conclusion

Prompt engineering plays a major role in controlling LLM behavior.  
While simple prompts can yield high accuracy, structured and example-driven prompts demonstrate superior reliability and consistency.

This completes **Task 1** of the assignment.

---

## 📂 Project Structure

