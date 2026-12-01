# Fiyori Zemicheal Teklu

**BSc Software Engineering** · United States International University–Africa
**Mastercard Foundation Scholar**

I am interested in responsible applied machine learning for public health and
agriculture, low-resource natural-language processing (including
English–Amharic), and careful evaluation of AI-enabled decision-support
systems.

## Research interests

- Applied machine learning for health and agriculture
- Low-resource NLP and machine translation
- Explainability, data governance, and responsible AI evaluation

## Technical experience

Tools used across the projects below include Python, SQL, HTML/CSS/JavaScript,
FastAPI, Django, PostgreSQL, SQLAlchemy, PyTorch, Hugging Face Transformers,
scikit-learn, XGBoost, TensorFlow/Keras, SHAP, pandas, NumPy, ChromaDB/RAG,
pytest, and GitHub Actions.

## AI & Research Projects

### [FarmSra AI](https://github.com/Fiyametarose/FarmSra-AI) — crop-health decision support

I developed this Django prototype to connect crop-leaf image assessment with
case history, local weather context, multilingual guidance, evidence-linked
retrieval, follow-up, and farmer-authorized expert consultation. It integrates
three MobileNetV2/Keras classifiers for 224 × 224 RGB images.

The project README documents these held-out accuracies in model-export
metadata:

| Crop | Classes | Accuracy in model metadata |
| --- | ---: | ---: |
| Tomato | 10 | 93.59% |
| Potato | 3 | 98.15% |
| Maize | 4 | 96.35% |

These are reported metadata values, not results independently reproduced for
this portfolio or evidence of field performance, calibration, disease severity,
or treatment effectiveness. The separately distributed model weights are not
included in the repository.

### [SENTINEL](https://github.com/Fiyametarose/SENTINEL-Outbreak-Prediction)

I developed a county-oriented disease-surveillance prototype that connects
symptom-based classification (132 symptom features and 44 disease classes)
with monthly forecasting, rule-based outbreak alerts, and resource-planning
heuristics. The API uses FastAPI and PostgreSQL/SQLAlchemy, with an optional
Prophet forecasting path. Model artifacts and source data are not included;
the prototype has no reproducible predictive-performance result and is not a
clinical service.

### [MotherCare AI](https://github.com/Fiyametarose/MotherCare-AI)

I developed a maternal-vitals research prototype with engineered features
including pulse pressure and mean arterial pressure, a synthetic-data
classification experiment, and an interface for exploring results. Training
uses a stratified 80/20 split; XGBoost is used when available, with
Random-Forest fallback, and feature explanations use SHAP or a documented
importance-based fallback. The generated risk tiers are derived from
illustrative rules, so its evaluation is synthetic-only and not clinical
evidence. The reproducible 1,500-row run measured 93.67% accuracy and 0.9055
macro-F1 on 300 held-out synthetic rows; these scores measure recovery of the
generated rules, not clinical outcomes. The
[evaluation report and chart](https://github.com/Fiyametarose/MotherCare-AI/tree/main/docs)
are in the repository. Optional local ChromaDB retrieval supports document
exploration.

### [English–Amharic NMT](https://github.com/Fiyametarose/English-Amharic-NMT)

I explored an English-to-Amharic sequence-to-sequence experiment using
Helsinki-NLP's Marian model and its `>>amh<<` target prefix. The published
scaffold specifies deterministic source-grouped train/validation/test splits,
validation-loss checkpoint selection, and held-out SacreBLEU evaluation. It
includes the 2,030-pair HornMT English–Amharic corpus under CC BY 4.0
([dataset attribution](https://github.com/Fiyametarose/English-Amharic-NMT/tree/main/datasets)).
The recovered historical CSV remains separate and local; any reported score
will be an internal source-grouped holdout, not an independent HornMT
benchmark result. No training result is claimed.

Related language-learning project: [LinguaFusion](https://github.com/yanetniguse/LinguaFusion)
combines machine-learning-driven translation with interactive lessons and
chatbot practice.

### [Voice Intent Assistant](https://github.com/Fiyametarose/Voice-Intent-Assistant)

During my internship at **Zemen Bazar**, I developed a voice-intent assistant
that connects speech input, a Hugging Face sequence classifier, intent-to-
response lookup, and text-to-speech. The public source uses model-configured
class labels and a local response map; microphone transcription is an explicit
opt-in because it sends audio to Google's speech service. No confidential
internship information, model weights, or dataset are included.

### [Concrete Strength Prediction](https://github.com/Fiyametarose/Concrete-Strength-Prediction)

I compared Ridge and KNN regression for concrete compressive-strength
prediction using the UCI Concrete Compressive Strength dataset (1,030
observations, CC BY 4.0). Standardization and hyperparameter selection use
training-fold-only preprocessing and 5-fold cross-validation. The reproduced
KNN result selected 7 neighbors with distance weighting and distance metric
`p=2`; it achieved RMSE 7.60 MPa, MAE 5.69 MPa, and R2 0.776 on the held-out
20% test set. These values supersede assignment-era results for the corrected
pipeline and do not claim a field-validated material model.

### [Medical Appointment No-Show Prediction](https://github.com/Fiyametarose/Medical-Appointment-NoShow-Prediction)

I rebuilt the final appointment no-show classification experiment with a
patient-grouped holdout, fold-safe encoding and scaling, SMOTE inside training
folds, KNN tuning, and threshold selection using training-only out-of-fold
probabilities. The Kaggle dataset is licensed CC BY-NC-SA 4.0 and raw
patient/appointment identifiers are not published. On the held-out patient
group, KNN reached 0.542 accuracy, 0.260 precision, 0.689 recall, 0.377 F1,
0.597 balanced accuracy, and 0.277 PR-AUC; the majority baseline had 0.799
accuracy and 0.201 PR-AUC. These results are not clinically validated.

### FarmBuddy research collaboration

My collaborative contribution to FarmBuddy was acknowledged in the ACM ICDA
2025 paper [*Quantifying Climate Change Effects on Crop Yield Using Machine
Learning: A Case Study with FarmBuddy*](https://doi.org/10.1145/3772726.3772853).
This is acknowledgment credit, not a claim of paper authorship. The original
[FarmBuddy repository](https://github.com/yanetniguse/agristreamlit) describes
crop recommendation from soil and environmental inputs. The earlier
[AgriGenius implementation](https://github.com/yanetniguse/AgriGenius_org) is
a related implementation of the same collaboration, not a separate
independent project. The cited paper concerns climate-aware crop-yield
prediction, a separate task. Its README describes OLS, Random Forest and
XGBoost models, climate-feature engineering, and RMSE/MAE/R² evaluation. No
numerical yield result is claimed here.

Crop recommendation is a multiclass classification task; crop-yield
prediction is a distinct regression task. Neither result should be confused
with FarmSra's crop-disease image-classification metadata above.

## Software Engineering Projects

### [Rose & Roots Restaurant](https://github.com/Fiyametarose/rose-roots-restaurant) — collaborative, under development

A restaurant management and self-ordering system built collaboratively.
**Technology:** Java 21, JavaFX, Spring Boot, PostgreSQL, REST APIs, Gradle,
and Flyway. The project is currently under development.

### [USIU Lost and Found](https://github.com/Mkara-21/Usiu_LostAndFoundWebsite) — collaborative campus application

A Flask and SQLite campus lost-and-found system. My contributions, merged in
[PR #12](https://github.com/Mkara-21/Usiu_LostAndFoundWebsite/pull/12),
include item reporting and search, ownership claims, authentication, safe
image uploads, application integration, and testing.

### [Recipe Website](https://github.com/Fiyametarose/recipie_project) — earlier frontend project

An earlier HTML, CSS, and JavaScript project featuring recipe pages,
responsive navigation, and chatbot integration.

### [Mood Journal for Android](https://github.com/Fiyametarose/Mood-Journal-Android) — Android application

A native mood-tracking and journaling app with drafts, search, date/mood
filters, editing, and deletion. Entries use local Room storage; Android backup
and device transfer are disabled. **Technology:** Java, Android SDK, AndroidX,
Room, and Gradle. [Download the unsigned debug APK](https://github.com/Fiyametarose/Mood-Journal-Android/releases/download/v1.0.0-debug/app-debug.apk)
(development build only; not a signed production release).

### [ShopHub](https://github.com/Fiyametarose/ShopHub) — multi-vendor e-commerce demo

A Django academic project with product search, buyer carts, checkout and refund
requests, and seller product, stock, and order tools. **Technology:** Python,
Django, SQLite for local development, PostgreSQL configuration, Stripe test
mode, and pytest. Synthetic data only; no live deployment or real transactions.

### [WordPress QA Testing](https://github.com/Fiyametarose/WordPress-QA-Testing) — collaborative case study

An April 2025 SWE3050 report documents 13 WordPress QA test cases using
Selenium/Python, PHPUnit/PHP, Docker/MySQL, WPScan, and manual responsive and
cross-browser checks. The original scripts and runnable environment were not
recovered, and the report's results are inconsistent and unreproduced.
Security observations are unverified, not confirmed vulnerabilities;
collaborator names are omitted from the public copy.

## Portfolio

Visit the [personal portfolio website](https://fiyametarose.github.io/portfolio/)
for project summaries and a genuine MotherCare prototype screenshot.
