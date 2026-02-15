# KBS Practical Quiz: AI Bio-Medical Lab Access System

**Student Name:** Claire Kimani  
**Reg Number:** 671206


---

## 1. Project Description
This project implements a **forward-chaining Knowledge-Based System (KBS)** tailored for a high-security AI Bio-Medical Research Wing within a university. The system automates access decisions by evaluating base facts—such as medical credentials, biometric scans, and safety certifications—against a defined production rule base to infer whether a user is granted entry. The scenario was customised to align with my interest in medicine and to maintain overall originality. The logic remains the same.



## 2. Technical Overview

### Logic & Inference
The system operates as a **Production System** using **Forward Chaining** logic. It begins with a "Fact Base" (initial assertions) and applies a "Rule Base" (IF-THEN statements). The inference engine performs a match-fire cycle: it matches current facts against rule conditions and "fires" the conclusion back into the fact base. This process repeats until the system reaches a **Fixed Point** (convergence), where no further facts can be derived from the existing logic.

### Architecture
- **State Management:** The Knowledge Base utilizes a `set()` for $O(1)$ fact lookups and inherent data integrity, ensuring that inferred facts are unique and atomic.
- **Functional Decoupling:** Rules are represented as a collection of `lambda` functions. This decouples the logical predicates from the engine's execution logic, allowing for highly extensible and complex boolean evaluations without modifying the core `KnowledgeBase` class.
- **Algorithm Complexity:** The engine implements a while-loop of convergence with a complexity of $O(n \cdot m)$ per pass (where $n$ is the number of rules and $m$ is the complexity of the condition check). A circuit-breaker flag (`new_inferences`) ensures the engine terminates immediately upon reaching a stable state.

#### Sources : Simplilearn and Google Gemini
---

## 3. How to Run
1. Open the file `kbs_quiz.ipynb` in any Jupyter environment (VS Code, JupyterLab, or Google Colab).
2. Execute all cells (`Run All`).
3. The engine will output the step-by-step inference process and the final entry decision.

## 4. Knowledge Base Components

### Facts Used
* `has_med_id`: User possesses a valid Medical Staff ID.
* `is_research_staff`: User is registered in the research database.
* `passed_thermal_scan`: User passed the automated health check.
* `valid_biometrics`: Fingerprint/Retina scan matches.
* `lab_safety_certified`: User has completed the latest safety training.

### Rules (IF–THEN Form)
1. **IF** `has_med_id` **THEN** `identity_confirmed`
2. **IF** `lab_safety_certified` **THEN** `safety_protocol_met`
3. **IF** `identity_confirmed` **AND** `is_research_staff` **THEN** `staff_access_validated`
4. **IF** `valid_biometrics` **AND** `passed_thermal_scan` **THEN** `physical_auth_passed`
5. **IF** `staff_access_validated` **AND** `physical_auth_passed` **THEN** `access_authorized`
6. **IF** `access_authorized` **AND** `safety_protocol_met` **THEN** `entry_granted` 

## 5. Final Decision Logic
The final decision is a binary check for the existence of the `entry_granted` fact within the final state of the Knowledge Base. If the fact exists, the system outputs: `FINAL DECISION: ENTRY GRANTED TO AI BIO-MED LAB`.
