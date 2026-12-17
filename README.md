# Characterizing Income-Based Disparities in Uncontrolled Hypertension (NHANES 2021–2023)

**A Reproducible Causal Decomposition and Survey-Weighted Biostatistics Pipeline**

* **Author:** Theophilus Botchway, MBA, MS  
* **Affiliation:** Master of Public Health Program, Department of Public Health, King Graduate School, Monroe University, 2501 Jerome Ave, Bronx, NY 10468  
* **Contact:** theophilusbotchway01@gmail.com  
* **Target Journal:** *JAMA Network Open* (Original Investigation)  
* **Estimated Runtime:** ~30 seconds in Google Colab (zero paid software required)

---

## 1. What Is This Project About? (Plain-English Summary)

Nearly half of all adults in the United States have high blood pressure (hypertension), which increases the risk of heart attack, stroke, and kidney disease. We wanted to answer a clear public health question using the newest post-pandemic federal health survey (**NHANES 2021–2023**):

> **Among U.S. adults who have been told by a doctor that they have high blood pressure, do people living in low-income households have worse blood pressure control than higher-income adults—and how much of that gap is explained by health insurance or blood pressure medication?**

### What We Found (Key Results)
1. **Nearly 6 in 10 Adults Are Uncontrolled:** Across U.S. adults with diagnosed hypertension (`n = 2,231`), **59.60%** (age-standardized: **59.36%**) still had uncontrolled blood pressure ($\ge 130/80	ext{ mmHg}$), and **8.05%** had severe hypertension ($\ge 160/100	ext{ mmHg}$).
2. **Big Insurance Gaps, Small Average Control Gaps:** Low-income adults (household income $\le 1.30	imes$ the federal poverty line) were **more than twice as likely to be uninsured** (`8.9%` vs. `4.3%`). However, overall uncontrolled blood pressure rates were high in both groups (`63.0%` vs. `59.8%`), yielding a modest adjusted Prevalence Ratio of **`1.045`** (total effect) and **`1.043`** (after adjusting for insurance and medication).
3. **Why the Gap Looks Small ("Diagnostic-Access Collider Bias"):** To be in the "diagnosed hypertension" group, a person first has to see a doctor and get diagnosed. Low-income adults without health insurance are much less likely to ever get diagnosed, so they get filtered out before the study even starts. When we added **undiagnosed** adults with high blood pressure back into the analysis (`n = 2,908`), the relative income gap vanished completely (**`aPR = 1.003`**). Meanwhile, severe blood pressure ($\ge 160/100	ext{ mmHg}$) remained higher in low-income adults (`10.2%` vs. `7.6%`; `aPOR = 1.315`).

---

## 2. Complete Repository & Submission File Map

Every file in this repository works together as a complete, peer-review-ready *JAMA Network Open* submission bundle:

| File Name | Role in the Project | Who Uses It? |
| :--- | :--- | :--- |
| **`README.md`** | Step-by-step beginner guide, plain-English methodology, and verification checkpoints. | Students, reviewers, and anyone reproducing the study. |
| **`nhanes_4tier_gold_standard-v3.ipynb`** | Complete Python notebook (Layers 1–6) that downloads CDC data, cleans variables, runs all survey-weighted models, and prints Tables 1–2 and Figure 1 counts. | Researchers and statistical reviewers verifying exact calculations. |
| **`Main_Manuscript_JAMA_Network_Open-v2.docx`** | Publication-ready *JAMA Network Open* manuscript (~2,780 words) with Key Points, Structured Abstract, Tables 1–2, AMA references, and disclosures. | Journal editors, faculty advisors, and clinical readers. |
| **`Supplemental_Online_Content_Biostatistics_Blueprint-v2.docx`** | Pre-Analytics Biostatistics Blueprint (Engine 1 + Engine 2 architecture, causal DAG, mathematical variance formulas, and sensitivity tables `eTable 1–2`). | *JAMA Network Open* statistical editors and biostatistics reviewers. |
| **`Figure_1_STROBE_Flowchart.png`** | High-resolution (300 DPI) participant exclusion waterfall from `N = 11,933` down to `n = 1,908` (and `n = 2,908` sensitivity). | Separate figure upload for the *JAMA Network Open* submission portal. |
| **`eFigure_1_Causal_DAG.png`** | High-resolution (300 DPI) Directed Acyclic Graph (DAG) showing how income, insurance, medication, and diagnosis connect to blood pressure. | Separate supplemental figure upload and teaching reference. |
| **`STROBE_and_AGReMA_Checklists_JAMA_Network_Open.docx`** | Completed 22-item **STROBE** (observational study) and 9-item **AGReMA** (mediation analysis) reporting checklists mapped to exact manuscript sections. | Mandatory EQUATOR reporting compliance upload for *JAMA Network Open*. |

---

## 3. One-Day Beginner Quickstart Guide (Run It Yourself in 30 Minutes)

Even if you have never written Python code before—such as a 12th-grade student doing a science fair or public health capstone—you can reproduce every single number in this paper using **Google Colab** (a free cloud notebook that runs in your web browser).

### Step 1: Open Google Colab
1. Go to [https://colab.research.google.com](https://colab.research.google.com) and sign in with any Google account.
2. Click **File $
ightarrow$ Upload notebook** and select **`nhanes_4tier_gold_standard-v3.ipynb`** from this repository https://github.com/BotchwayTheo/nhanes-hypertension-causal-DAG.

### Step 2: Run the Code Cells in Order (Layers 1 through 6)
Click the **Play button (`▶`)** on the left side of each code cell from top to bottom (or click **Runtime $
ightarrow$ Run all**):

* **Layer 1 (Data Ingestion):** Automatically connects to the official CDC NHANES 2021–2023 server and downloads 5 federal data files (`DEMO_L.xpt`, `BPQ_L.xpt`, `BPXO_L.xpt`, `BMX_L.xpt`, `HIQ_L.xpt`).
  * *Offline Fallback Tip:* If your school or office firewall blocks direct downloads from `wwwn.cdc.gov`, visit the [CDC NHANES 2021–2023 Data Files page](https://wwwn.cdc.gov/nchs/nhanes/continuousnhanes/default.aspx?Cycle=2021-2023), download those 5 `.xpt` files to your computer, and drag-and-drop them into the **Files** folder icon on the left sidebar of Google Colab. Layer 1 will automatically detect `[CACHE]` and load them!
* **Layer 2 (Feature Engineering & Quality Gates):** Cleans CDC missing codes (`7` = Refused, `9` = Don't know), averages up to 3 blood pressure readings per person, defines low income (`INDFMPIR <= 1.30`), and checks that survey design weights are valid (`Gate 1` and `Gate 2`).
* **Layer 3 (Survey Variance Engine):** Loads our custom `taylor_domain_prop()` function, which calculates nationally representative percentages and exact **Korn–Graubard 95% confidence intervals**.
* **Layer 4 (Tier 1 Surveillance & Age-Standardization):** Prints the national crude (`59.60%`) and 2000 U.S. Census age-standardized (`59.36%`) prevalence of uncontrolled blood pressure.
* **Layer 5 (Tiers 2–4 Causal Decomposition & Gate 3 Audit):** Runs the modified Poisson and logistic regression models (`3A`, `3B`, `3C`, and `Tier 4`) and checks whether our numbers pass federal NCHS publication reliability rules (`Gate 3`).
* **Layer 6 (STROBE Waterfall, Table 1, & Exact P-Values):** Prints all exclusion counts for `Figure 1`, baseline characteristics for `Table 1`, and two-sided P-values for `Table 2`.

---

## 4. Plain-Language Guide to the Biostatistics Concepts

Why didn't we just take a simple average or run basic logistic regression? Here is what each statistical tool in our code does in everyday terms:

| Technical Term in Code | Plain-English Translation | Why It Matters |
| :--- | :--- | :--- |
| **Survey Weights (`WTMEC2YR`) & Clusters (`SDMVSTRA`, `SDMVPSU`)** | NHANES intentionally oversamples certain groups so small populations are accurately measured. Survey weights scale each person (`n = 2,231`) up to represent all ~100+ million U.S. adults with diagnosed hypertension. | Without survey weights, percentages reflect the clinic sample rather than the true United States population. |
| **Taylor Linearization & Singleton Stratum Centering** | Because NHANES samples people in geographic clusters (counties/neighborhoods) rather than purely at random, standard error formulas must account for cluster similarity. If a subgroup leaves only 1 cluster in a stratum (`n_h == 1`), we center it on the overall grand mean. | Prevents artificially tiny error bars and false-positive P-values. |
| **Korn–Graubard 95% Confidence Intervals** | A special beta-distribution confidence interval built specifically for complex federal health surveys. | Standard bell-curve intervals can accidentally dip below `0%` or exceed `100%` in smaller subgroups; Korn–Graubard intervals never do. |
| **Modified Poisson Regression (`aPR`) vs. Logistic Regression (`aPOR`)** | Logistic regression outputs **Odds Ratios**. When an outcome is rare (`<10%`, like severe BP at `8.05%`), odds ratios match risk ratios. When an outcome is common (`~60%`), odds ratios blow up (`1.116` vs. `1.043`—a **2.7x exaggeration** of the excess risk). | Using Modified Poisson regression with a log link gives the true **Adjusted Prevalence Ratio (`aPR`)**. |
| **Causal Decomposition (`Model 3A` vs. `Model 3B`)** | **Model 3A (Total Effect)** measures the overall income gap adjusting only for background traits (age, sex, race/ethnicity, BMI). **Model 3B (Direct Effect)** adds insurance (`HIQ011`) and BP pills (`BPQ150`) to see how much of the gap shrinks when those pathways are blocked. | Separates upstream social factors from downstream healthcare access. |
| **Collider-Bias Sensitivity (`Model 3C`)** | Conditioning on "doctor-diagnosed hypertension" (`BPQ020 = 1`) acts like a bouncer at a club door: people without insurance can't easily get inside. **Model 3C** removes that door by including anyone with high measured BP (`>= 130/80 mmHg`), diagnosed or not. | Proves that diagnostic access filters out uninsured low-income adults, shrinking `aPR` from `1.045` to `1.003`. |

---

## 5. Verification Checkpoints (How to Know Your Run Succeeded)

When you run all 6 layers of **`nhanes_4tier_gold_standard-v3.ipynb`**, verify that your console output matches these exact benchmark figures:

* **Layer 2 Output:** `[SUCCESS] Baseline set completed. cascade domain n=2,231`
* **Layer 4 Output (Tier 1):**
  * `Crude Point Prevalence:          59.60% (95% KG CI: [56.69%, 62.47%])`
  * `Age-Standardized Prevalence:     59.36% (SE: 1.89%)`
* **Layer 5 Output (Tiers 2–4 & Gate 3):**
  * `Prevalence Difference (PD):      +3.30% (SE: 2.45%)`
  * `Unadjusted Prevalence Ratio (PR): 1.054 (95% CI: [0.956, 1.163])`
  * `3A. Total Effect aPR:            1.045 (95% CI: [0.937, 1.165])`
  * `3B. Direct Effect aPR:           1.043 (95% CI: [0.934, 1.165])`
  * `    Diagnostic Logistic aPOR:    1.116 (Inflated logit comparison)`
  * `3C. Collider Sensitivity aPR:    1.003 (95% CI: [0.941, 1.070])`
  * `Severe BP Prevalence:            8.05%`
  * `Survey Logistic aPOR:            1.315 (95% CI: [0.836, 2.070])`
  * `Effective Sample Size (n_eff):   1345.5`
  * `FINAL VERDICT:                   PASS - PUBLISHABLE`
* **Layer 6 Output (STROBE & Table 1):**
  * `Step 1 (DEMO_L, WTMEC2YR > 0): n = 11,933` $
ightarrow$ `Step 5 (Complete-case pit_reg): n = 1,908` (`Low Income: n = 457 [20.9%]`, `Higher Income: n = 1,451 [79.1%]`)

---

## 6. Software Dependencies

The notebook uses standard scientific Python libraries pre-installed in Google Colab:
* `python >= 3.10` (verified on Python `3.13`)
* `numpy`
* `pandas`
* `scipy`
* `statsmodels`
* `requests`

---

## 7. Citation & Data Attribution

* **Data Source:** Centers for Disease Control and Prevention (CDC), National Center for Health Statistics (NCHS). *National Health and Nutrition Examination Survey Data (August 2021–August 2023)*. Hyattsville, MD: U.S. Department of Health and Human Services. Available at: https://wwwn.cdc.gov/nchs/nhanes/
* **How to Cite This Work:**  
  Botchway T. *Characterizing Income-Based Disparities in Uncontrolled Hypertension: A Robust Causal Decomposition and Survey-Weighted Analysis of NHANES 2021–2023*. Department of Public Health, King Graduate School, Monroe University; 2026.
