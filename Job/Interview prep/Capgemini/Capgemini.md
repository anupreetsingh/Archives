# Capgemini – Junior Data Scientist

## Capgemini

- French IT services and consulting company, HQ Paris. About 340,000 employees, about €22B revenue (2024). 180k in India and 17k in USA.
- Business model: clients hire it to design, build and run their technology; it bills for consultant time or a fixed project price.
- Three main lines of work:
  - Strategy and transformation (Invent): decides what to change and why. Example: recommending the bank move fraud checks to real-time ML, with a business case and roadmap. The output is advice and plans, not code.
  - Applications and technology: builds it. Example: the fraud model, the data pipelines and the app integration. The output is working software. Your I&D(Insights & Data) role sits closest to this one.
  - Engineering and operations: these are two separate pieces.
    - Engineering is R&D for physical products, such as software for cars, aircraft or medical devices. It mostly serves manufacturers, not banks.
    - Operations runs systems after launch: monitoring, support and outsourced business processes, on a multi-year contract.
- Insights & Data is its data, analytics and AI practice. FS Insights & Data does that work for financial services clients, and a Junior Data Scientist there is placed on client projects building ML and AI solutions for them.

## The role

- Team: FS Insights and Data, North America (from recruiter Kiran Athawale's email signature). FS = Financial Services.
- Interview: in person, Wed Oct 28, 1:00 PM ET (window 11 AM–4:30 PM), 79 5th Ave #300, New York, NY 10003. Slot confirmation expected Mon Oct 26.
- Consulting model: you work from a Capgemini office (NYC) or a client site anywhere in the US. Clients in this practice are banks, card issuers, insurers.
- What I confirmed in writing (stay consistent with these if asked again):
  - Experience: 2.3 years
  - Location: Baltimore, MD
  - Expected salary: $72,000 (Capped for this role)
  - Work authorization: OPT EAD until Jul 30, 2027, eligible for 24-month STEM OPT extension
  - Preferred office: New York

### Experience breakdown (if asked how 2.3 years adds up)

| Role | Dates | Months |
|---|---|---|
| Turfco Landscape Co., SDE (Surrey, BC) | Jan 2023 – Jun 2024 | 18 |
| PMA, Software Engineer (AI) Intern | Sep 2025 – Dec 2025 | 3 |
| Platinum Business Services, Data AI Engineer | Dec 2025 – present | ~10 |

Raw total: ~2.6 years.
Excluding Internship: 2 year and 3 months

### Policies to be ready for

- In-person identity check: carry passport, EAD card, and a printed resume.
- Background check: they may ask for W-2s, bank statements, IRS transcripts. Turfco was in Canada, so its proof is a T4 slip and offer/relieving letters, not a W-2. Gather these now.
- Relocation: if Capgemini pays relocation and I leave within a year, I may have to repay it.

## The people

### Kiran Athawale – recruiter

- Senior Talent Acquisition Specialist, Pune; joined Capgemini Oct 1st 2026.
- Not technical. Owns scheduling and logistics. Ask Kiran on Monday for: interview format, number of rounds, interviewer names, whether there is a live coding or SQL component, how long to plan for.

### Vishal Dixit – referrer

- Principal GenAI Architect / Portfolio Manager, Capgemini FS, NYC, 7 years at Capgemini (Lead Data Scientist → Sr. Manager → Portfolio Manager).
- Builds for banking clients: multi-agent systems on LangGraph, enterprise RAG, AI copilots for operations, dispute intelligence for credit card operations, fraud and risk models, LLM evaluation and monitoring, AI governance dashboards.
- Stack: Python, PySpark, AWS, Databricks, vector DBs, SQL.
- Has run 200+ technical interviews, so he or someone on his team is likely in the loop.
- His posts ask for people who take GenAI "from POC to production".

## Job Requirements

Position Requirements, verbatim from Kiran's email:

- Master's or Ph.D. in Computer Science, Data Science, Statistics, Applied Mathematics, Operations Research, or a related field
- 2 to 3 years of experience in AI, Machine Learning, Data Science, Advanced Analytics, or related areas
- Experience with supervised and unsupervised machine learning, predictive modeling, recommender systems, deep learning, and graph-based learning techniques
- Hands-on experience with NLP frameworks, Generative AI solutions, and Large Language Models (LLMs)
- Experience in optimization and analytical problem-solving
- Knowledge of model evaluation, tuning, deployment, and scalability
- Strong communication and presentation skills, with the ability to work effectively with both business and technical stakeholders

### Evidence of Alignment

| JD requirement | My evidence |
|---|---|
| MS in CS / DS / related | MS CS, UMBC, 3.8 GPA, May 2026 |
| 2–3 yrs AI / ML / DS | Turfco + PMA + Platinum |
| Supervised & unsupervised ML, predictive modeling | LightGBM quote-to-booking model; seasonal regression at 12% MAPE; k-means segmentation on Santander |
| Recommender systems | Turfco add-on recommender (A/B tested); Santander next-best-offer (ALS vs LightGBM ranker, MAP@7 +25%) |
| Deep learning | LoRA fine-tuning Granite Guardian; CNN transfer learning (ResNet50, DenseNet169, MobileNetV2) |
| Graph-based learning | GraphSAGE over NIST 800-53 related-control links, AUC 0.84 → 0.88 |
| NLP, GenAI, LLMs | Guard classifiers, RAG layer, tool-calling compliance agent, PMA rubric-scoring platform |
| Optimization | Turfco pricing-rule multipliers optimized for expected revenue above a margin floor |
| Evaluation, tuning, deployment, scalability | Threshold sweep on dev split, leak-free held-out split, 8-bit GGUF quantization and p99 latency, EKS + CI/CD |
| Communication with business stakeholders | Presented control gaps to bank/credit-union risk leads; presented A/B lift to Turfco owners |

Financial-services angle (lead with this): bank and credit-union compliance work (FFIEC, NYDFS Part 500), the Santander retail-banking recommender, and a gap-risk classifier. These map directly to Vishal's dispute, fraud, and governance work.

### Gaps and how to address them

- PySpark / Databricks: not on resume. Know the DataFrame API basics (`groupBy().agg()`, joins, window functions) and be honest: "I've done this at pandas scale (13.6M rows); the API maps closely to PySpark."
- LangGraph: not used; I've built a tool-calling agent directly. Know what LangGraph is (agent workflow as a state graph: nodes are steps, edges are transitions, shared state passed between them) and how my agent would map onto it.
- Azure OpenAI / AWS Bedrock: I've used AWS EKS, not Bedrock. Know Bedrock is AWS's managed API for hosted foundation models.

## Behavioral Questions

### Elevator Pitch

Outline, not a script:

1. MS CS at UMBC, focused on ML, NLP, and LLMs.
2. Currently Data AI Engineer at Platinum: AI for bank and credit-union compliance (RAG, tool-calling agent, risk classifier with a GNN) and safety classifiers for an LLM chat app; deployed on AWS EKS.
3. Before that, classical data science at Turfco: demand forecasting, conversion modeling with pricing optimization, a recommender with an A/B test, results presented to owners.
4. Why here: I want to apply ML and GenAI in financial services from prototype to production, with client-facing work.

### Why work here

###
