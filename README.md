# Awesome-AI-Governance-Compliance

# Awesome AI Governance & Compliance [![Awesome](https://awesome.re)](https://awesome.re)



Top AI Governance Compliance (Opensource) 🌟 Star if you like it! 🌟



A curated list of the best open-source AI governance & compliance software, AI risk management & audit frameworks, LLM guardrails & policy enforcement gateways, fairness/bias & explainability toolkits, PII/data privacy & lineage engines, red-teaming & safety evaluation suites, and commercial SaaS AI governance platforms.



## Contents



- [Open-Source Software](#open-source-software)

  - [AI Governance, Model Risk Management & Audit Toolkits](#ai-governance-model-risk-management--audit-toolkits)

  - [LLM Guardrails, Policy Enforcement & AI Security Gateways](#llm-guardrails-policy-enforcement--ai-security-gateways)

  - [AI Fairness, Bias Detection & Model Explainability (XAI)](#ai-fairness-bias-detection--model-explainability-xai)

  - [AI Red-Teaming, Safety Testing & Vulnerability Scanners](#ai-red-teaming-safety-testing--vulnerability-scanners)

  - [PII Detection, Data Privacy, Lineage & Model Registries](#pii-detection-data-privacy-lineage--model-registries)

  - [Compliance-as-Code & Regulatory Policy Engines (EU AI Act / NIST AI RMF)](#compliance-as-code--regulatory-policy-engines-eu-ai-act--nist-ai-rmf)

- [SaaS / Hosted Platforms](#saas--hosted-platforms)

- [Contributing](#contributing)

- [License](#license)



---



## Open-Source Software



### AI Governance, Model Risk Management & Audit Toolkits



* [VerifyML](https://verifyml.com) - Open-source governance toolkit for creating automated model cards, fairness assessments, explainability reports, and audit documentation. ([Source Code](https://github.com))

* [Model Card Toolkit (Google)](https://github.com) - Open-source toolset for automating the generation of structured Model Cards detailing intended use, limitations, and evaluation metrics.

* [MLflow (Model Registry & Governance)](https://mlflow.org) - Open-source MLOps and LLMOps platform providing model versioning, lineage tracking, approval stage transitions, and audit trails. ([Source Code](https://github.com))

* [KitOps](https://kitops.ml) - Open-source packaging and versioning standard (ModelKits) for bundling AI models, datasets, code, and governance metadata into tamper-evident OCI artifacts. ([Source Code](https://github.com))

* [AIBOM / SPDX AI Profile Tools](https://spdx.dev) - Open-source software bill of materials (SBOM/AIBOM) standards and generators for cataloging AI model dependencies, licenses, and training datasets. ([Source Code](https://github.com))



### LLM Guardrails, Policy Enforcement & AI Security Gateways



* [NeMo Guardrails (NVIDIA)](https://github.com) - Open-source toolkit by NVIDIA for adding programmable topical, safety, fact-checking, and jailbreak guardrails to LLM applications.

* [Guardrails AI](https://guardrailsai.com) - Open-source Python framework for validating LLM inputs and outputs against structural, ethical, PII, and hallucination risk policies. ([Source Code](https://github.com))

* [Llama Guard / Purple Llama (Meta)](https://github.com) - Open-weights safety classification models and cybersecurity benchmarks for moderating human-AI conversations against harm taxonomies.

* [LLM Guard (Protect AI)](https://llm-guard.com) - Comprehensive open-source security toolkit for sanitizing prompts, detecting prompt injections, redacting PII, and preventing data leakage. ([Source Code](https://github.com))

* [LiteLLM Proxy (AI Governance Gateway)](https://litellm.ai) - Open-source AI gateway providing centralized RBAC, virtual API keys, spend budgets, audit logging, and guardrail hooks across 100+ LLMs. ([Source Code](https://github.com))

* [Portkey AI Gateway](https://portkey.ai) - Open-source AI gateway offering real-time guardrails, compliance logging, rate limiting, and fallback policies for enterprise LLM traffic. ([Source Code](https://github.com))



### AI Fairness, Bias Detection & Model Explainability (XAI)



* [AI Fairness 360 (IBM AIF360)](https://ibm.com) - Comprehensive open-source toolkit by IBM containing 70+ fairness metrics and bias mitigation algorithms for datasets and ML models. ([Source Code](https://github.com))

* [AI Explainability 360 (IBM AIX360)](https://ibm.com) - Open-source library supporting interpretability and explainability of datasets and machine learning models across tabular, text, and image domains. ([Source Code](https://github.com))

* [Fairlearn (Microsoft)](https://fairlearn.org) - Open-source Python package empowering data scientists to assess and improve the fairness of AI systems across demographic groups. ([Source Code](https://github.com))

* [Responsible AI Toolbox (Microsoft)](https://responsibleaitoolbox.ai) - Integrated open-source suite combining error analysis, interpretability, counterfactuals, and causal decision-making dashboards. ([Source Code](https://github.com))

* [SHAP (SHapley Additive exPlanations)](https://readthedocs.io) - Game-theoretic open-source approach to explain the output of any machine learning model for regulatory auditability. ([Source Code](https://github.com))

* [LIME (Local Interpretable Model-agnostic Explanations)](https://github.com) - Open-source library for explaining individual predictions of black-box classifiers and NLP models.

* [Aequitas](https://github.com) - Open-source bias and fairness audit toolkit enabling data scientists and policymakers to audit predictive models for discrimination.

* [Evidently AI](https://evidentlyai.com) - Open-source ML and LLM observability framework for monitoring data drift, model quality, bias, and production compliance metrics. ([Source Code](https://github.com))



### AI Red-Teaming, Safety Testing & Vulnerability Scanners



* [Giskard](https://giskard.ai) - Open-source testing and quality assurance framework for AI models and LLMs, scanning for bias, hallucinations, prompt injection, and robustness flaws. ([Source Code](https://github.com))

* [Garak (NVIDIA)](https://garak.ai) - Open-source LLM vulnerability scanner probing models and agents for jailbreaks, data leakage, toxicity, and prompt injection weaknesses. ([Source Code](https://github.com))

* [PyRIT (Microsoft)](https://github.com) - Python Risk Identification Tool for generative AI, an open-source framework for automated adversarial red-teaming of AI systems.

* [Promptfoo](https://promptfoo.dev) - Open-source CLI and library for automated LLM red-teaming, compliance policy testing (OWASP LLM Top 10, NIST), and regression evaluation. ([Source Code](https://github.com))

* [Adversarial Robustness Toolbox (IBM ART)](https://github.com) - Open-source Python library for defending and evaluating machine learning models against evasion, poisoning, extraction, and inference attacks.



### PII Detection, Data Privacy, Lineage & Model Registries



* [Microsoft Presidio](https://github.io) - Open-source context-aware PII detection and anonymization SDK for text and images prior to LLM ingestion or model training. ([Source Code](https://github.com))

* [OpenLineage](https://openlineage.io) - Open standard for metadata and lineage collection, tracking datasets, jobs, and AI training pipelines from source to model deployment. ([Source Code](https://github.com))

* [OpenMetadata](https://open-metadata.org) - Unified open-source platform for data discovery, observability, PII classification, and governance across data and AI assets. ([Source Code](https://github.com))

* [DataHub](https://datahubproject.io) - Open-source metadata platform providing end-to-end lineage, compliance tagging, and governance for ML features, datasets, and models. ([Source Code](https://github.com))

* [ModelScan (Protect AI)](https://github.com) - Open-source security scanner that detects unsafe serialization attacks and malicious code embedded inside ML model files (Pickle, H5, SavedModel).



### Compliance-as-Code & Regulatory Policy Engines (EU AI Act / NIST AI RMF)



* [Open Policy Agent (OPA)](https://openpolicyagent.org) - General-purpose policy engine for enforcing fine-grained AI access controls, data residency rules, and automated compliance gates. ([Source Code](https://github.com))

* [OSCAL (NIST Open Security Controls Assessment Language)](https://nist.gov) - Open-source machine-readable standard by NIST for automating compliance documentation and control assessments. ([Source Code](https://github.com))

* [CISO Assistant](https://intuitem.com) - Open-source GRC (Governance, Risk, and Compliance) platform supporting NIST AI RMF, ISO 42001, EU AI Act, and SOC 2 compliance workflows. ([Source Code](https://github.com))



---



## SaaS / Hosted Platforms

### Sector Overview & Market Dynamics

The global AI governance market is estimated at **$418M–$492M in 2026** (with broader Responsible AI and GRC overlays reaching **$2.6B–$3.8B+**), growing at a **25%–36%+ CAGR** driven by mandatory frameworks like the EU AI Act and NIST AI RMF. The sector is **moderately fragmented**, characterized by agile specialized startups competing alongside hyperscalers and established GRC vendors that are gradually driving consolidation.

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Est. Revenue / Funding) |
| :--- | :--- | :--- | :--- | :--- |
| [Holistic AI](https://holisticai.com) | Enterprise AI governance, risk, and compliance platform offering automated model auditing, bias/robustness testing, and global regulatory tracking. | Custom enterprise quote (scoped by org size & AI systems; via sales) | No public self-serve free tier; pilot/demo evaluations arranged via sales | ~$8M–$13M est. ARR |
| [Credo AI](https://credo.ai) | Comprehensive enterprise AI governance platform automating risk assessments, EU AI Act and NIST AI RMF compliance, vendor oversight, and policy packs. | Custom enterprise quote (scoped by number of AI use cases/models; via sales) | No public self-serve free tier or free trial; demo via sales | ~$3.7M–$7.9M est. revenue ($41.3M total funding) |
