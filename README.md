# Employee Churn Prediction Using IBM SPSS Modeler

A predictive analytics and data-mining project designed to identify employees at risk of leaving an organization ("Churned") versus remaining ("Active") based on HR metrics, compensation, workload, and satisfaction scores.

**Institution:** Bhawanipur Global Campus, Kolkata  
**Course:** Predictive Analytics (VAC IBM)  
**Submitted By:** Rishita Das (Roll No: `23441925006`, Class: BBA 3rd Sem)  
**Submitted To:** Mr. Robin Tyagi  

---

## 📌 Project Overview & Problem Statement

Frequent employee turnover leads to high recruitment and training costs, loss of skilled talent, and operational disruptions. From an HR perspective, proactively identifying employees likely to leave enables targeted engagement and retention strategies.

* **Objective:** Build and evaluate predictive classification models in **IBM SPSS Modeler 19.0** to categorize employees as `Active` or `Churned`.
* **Dataset Scale:**
  * **Training Dataset:** 30,000 historical employee records across 20 fields (`PayWell_Employee_Churn.xlsx`).
  * **Testing Dataset:** 10,000 separate employee records across 20 fields (`PayWell_2_EmployeeChurn.xlsx`).

---

## 📂 Repository Contents

| File Name | Description |
| :--- | :--- |
| `IBM PROBLEM STATEMENT.pdf` | Official HR problem statement outlining business context, dataset sizes, and project goals. |
| `IBM project procedure.pdf` | Complete step-by-step documentation with screenshots of data ingestion, modeling, evaluation, and testing. |
| `IBM project stream.pdf` | Visual export of the complete IBM SPSS Modeler 19.0 stream architecture (training and testing pipelines). |
| `PayWell_Employee_Churn.xlsx` | Training dataset containing 30,000 historical employee records used to build and evaluate the classification models. |
| `PayWell_2_EmployeeChurn.xlsx` | Testing dataset containing 10,000 employee records (`TESTEMP100001` – `TESTEMP110000`) used to score and evaluate the winning model. |
| `README.md` | Project overview, dataset schema, methodology, and model evaluation findings. |

---

## 📊 Dataset Schema

Both the training and testing datasets contain **20 attributes**:

* **Identifiers & Demographics:** `employee_id` (Typeless/None), `gender` (Flag), `age` (Continuous)
* **Role & Work Setup:** `employment_level` (Entry/Mid/Senior Level), `region` (Central/East/North/South/West), `work_arrangement` (Hybrid/On-site/Remote), `recruitment_source`
* **Workload & Performance:** `projects_completed_12m`, `days_since_last_promotion`, `overtime_percentage`, `absences_12m`, `training_hours_week`, `last_performance_review`
* **Compensation & Benefits:** `monthly_salary_inr`, `annual_compensation_inr`, `benefit_plan`, `bonus_eligible`
* **Engagement & Target:** `employee_grievances`, `job_satisfaction_score` (1.0–5.0), **`churn_status`** (`Churned` / `Active` — **Target Variable**)

---

## ⚙️ Methodology & SPSS Modeler Workflow

### Phase 1: Model Development (Training Stream)
1. **Data Ingestion (`Excel` & `Table` Nodes):** Imported the 30,000-record training dataset (`PayWell_Employee_Churn.xlsx`) and inspected the raw records.
2. **Field Configuration (`Type` Node):** Defined measurement levels and assigned roles, setting `churn_status` as the **Target** and key features (`gender`, `age`, `employment_level`, `projects_completed_12m`, `job_satisfaction_score`, etc.) as **Inputs**.
3. **Model Training:** Trained three supervised classification models in parallel:
   * **CHAID** (Decision Tree)
   * **Neural Net** (Multi-layer Perceptron)
   * **Random Trees** (Ensemble Decision Trees)
4. **Model Evaluation (`Analysis` Node):** Compared model coincidence matrices and accuracy metrics on the training data.

### Phase 2: Model Deployment & Testing (Testing Stream)
5. **Testing Data Prep (`Excel` & `Table` / `Type` Nodes):** Imported the 10,000-record `PayWell_2_EmployeeChurn.xlsx` dataset and aligned field types/roles with the training stream.
6. **Scoring (`Random Trees` Model Nugget):** Applied the trained **Random Trees** nugget to score the testing dataset.
7. **Post-Processing (`Filter` & `Select` Nodes):**
   * Filtered out 14 non-essential fields and renamed model output fields (`$R-churn_status` → `churn_possibility`, `$RC-churn_status` → `churn_ratio`).
   * Applied a `Select` node to isolate high-risk records, yielding **1,278 predicted churn candidates** across 8 key columns for HR review.

---

## 📈 Model Comparison & Key Findings

| Model | Overall Accuracy | Correct / Total | Key Observation |
| :--- | :---: | :---: | :--- |
| **CHAID** (`$R-churn_status`) | 82.60% | 24,779 / 30,000 | Predicted all 30,000 records as `Active` (0 `Churned` identified). |
| **Neural Net** (`$N-churn_status`) | 82.62% | 24,785 / 30,000 | Identified only 105 out of 5,221 actual `Churned` employees. |
| **Random Trees** (`$R1-churn_status`) | **65.60%** | 19,681 / 30,000 | **Selected Model:** Successfully identified **3,594 out of 5,221** actual `Churned` employees (~68.8% recall), making it far more effective for HR retention intervention despite lower overall accuracy. |

### Top Predictor Importance
* **Random Trees:** `age` (most important), followed by `job_satisfaction_score`, `gender`, `projects_completed_12m`, and `employment_level`.
* **CHAID & Neural Net:** `projects_completed_12m` and `job_satisfaction_score` ranked as the strongest drivers.

---

## 🛠️ Tools Required

* **IBM SPSS Modeler 19.0** (to open and execute `.str` stream files)
* **Microsoft Excel** (to view `.xlsx` datasets)
* **PDF Viewer** (to review the problem statement, procedure documentation, and stream diagram)
