# Sample answers

Ten likely questions, with answers to say out loud. Each runs about 60–90 seconds. Every number matches the resume.

## 1. Tell me about yourself.

Sure. I'm Anupreet. I finished my Master's in Computer Science at UMBC in May, focused on machine learning, NLP and LLMs, and for almost a year I've been a Data AI Engineer on the R&D team at Platinum Business Services.

At Platinum, most of my work is AI for compliance in financial services. Our platform checks whether an organization's security documentation actually meets the NIST 800-53 controls, and I built its RAG layer, a tool-calling agent that drafts findings for analysts to sign off, and a graph neural network that predicts which controls are likely to have gaps. I also worked directly with compliance teams at banks and credit unions to extend the platform to FFIEC and NYDFS Part 500, and I presented the gaps we found to their risk leads. Alongside that, I tuned and fine-tuned the safety classifier that screens every message in a children's AI chat app.

During my Master's I interned at PMA, where I built an LLM platform that reviews trainees' product documents against a coach's rubric. And before my Master's, I spent a year and a half at Turfco, a landscaping company in British Columbia, doing classical data science: a demand forecast that drove crew staffing, a booking model I used to optimize pricing, and a recommender I A/B tested and presented to the owners.

What ties it all together is taking a model from a notebook to something a business actually runs, and explaining it to the people who depend on it. That's what I'd love to do for Capgemini's financial-services clients.

## 2. Why Capgemini, and why are you looking to move now?

Two reasons, and they're connected.

First, the part of my work I enjoy most is the financial-services side: sitting with a bank's compliance team, mapping NYDFS rules onto controls, and turning model output into something their risk leads can act on. FS Insights & Data does that every day, for banks, card issuers and insurers, at a scale a small R&D team can't offer. I'd see far more problems, like fraud, disputes, risk and customer analytics, and far more ways of solving them.

Second, the stage of the work. Plenty of teams can build a GenAI demo. The hard part is getting it into production in a regulated environment: evaluation, guardrails, data that can't leave the network, and people who have to sign off before anything counts. That's the part I've been doing, and taking GenAI from POC to production for banks is exactly what this practice does. I'd also get to learn from people who've done it many times, which matters a lot to me this early in my career.

So I'm not running away from anything. I've learned a lot at Platinum. I'm moving toward broader client work in the industry I want to build my career in.

## 3. Why do you think you're a good fit for this role?

Three reasons.

First, coverage. The role asks for a wide range: supervised and unsupervised learning, recommenders, deep learning, graph learning, GenAI, optimization and deployment. I've applied every one of those to a real problem, not just in coursework. Gradient boosting and a seasonal regression at Turfco, along with a pricing optimization. K-means segmentation and a LightGBM ranker on Santander's banking data. CNN transfer learning in my research. A GraphSAGE model, a RAG layer and an agent at Platinum, deployed on AWS EKS with CI/CD.

Second, the domain. I've worked with bank and credit-union compliance teams on FFIEC and NYDFS Part 500, so I know what it means when a model's output has to stand up in front of an examiner: citations, sign-off, a clear trail from the answer back to the evidence.

Third, I can talk to both sides. I've presented control gaps to risk leads, and A/B test results to business owners who don't care about AUC. They care about what to do next, and I'm comfortable framing results that way.

And one more thing about how I work: I like to understand the layer underneath the tool I'm using. At Platinum I debugged a memory issue by looking at how the model weights were actually sitting in the operating system's page cache. That habit makes me faster at debugging, and much better at explaining trade-offs to a client.

## 4. In what capacity have you worked with GenAI and LLMs?

I'd put it in three layers.

The first is building systems around LLMs. At Platinum I built the RAG layer of our compliance platform. Documents are chunked and embedded into Qdrant, with fallbacks across five embedding models and across GPT, Claude and Llama. When the first index didn't give the model enough evidence to cite, we re-ran the query on the next one, and that took assessment accuracy from 64% to 92%. On top of it I built a tool-calling agent that drafts findings for analysts, which cut a review from days to under ten minutes. At PMA I built the same pattern for document review, with schema-validated output and a human in the loop.

The second is adapting models. For a children's chat app, I tuned IBM's Granite Guardian classifier by sweeping thresholds on its probabilities, and I benchmarked it against Llama Guard 3 and Qwen3Guard. They all performed about the same, which told me the problem was the policy, not the model. So we wrote age-banded labels and I LoRA fine-tuned Granite Guardian with Hugging Face PEFT and TRL. Misses went from 13.9% to zero out of 210 on a held-out set. I also quantized a fine-tuned model to 8-bit GGUF with llama.cpp to test a CPU fallback.

The third is the production side: evaluation, latency and data control. For example, we served Llama through Ollama inside our own Kubernetes cluster, so on that path client documents never leave the network. For a bank, that's often the difference between a demo and something they'll actually approve.

## 5. And what's your experience on the data science side?

Most of my classical data science was at Turfco, plus a retail-banking project on Santander's data.

At Turfco I owned three models end to end. A weekly demand forecast per service line, a seasonal regression in statsmodels with weather and quote volume, at 12% error. We turned it into crew staffing plans for a spring peak about ten times a January week. Then a LightGBM model of whether a quote gets booked, which I used to optimize the pricing-rule multipliers for expected revenue without going under the owners' margin floor. Conversion went from 31% to 38%. And an add-on recommender for the quote page, which I A/B tested against fixed suggestions: the attach rate went from 14% to 18%.

On the Santander project, I cleaned 13.6 million monthly records for about 950,000 customers, segmented them with k-means into six profiles, and built a next-product recommender. A tuned LightGBM ranker beat ALS matrix factorization by 25% on MAP@7, on a time-based split.

And at Platinum, I built a gap-risk classifier for compliance controls: LightGBM first, at an AUC of 0.84, then a GraphSAGE model over the links between related controls, which reached 0.88.

The common thread is that every model fed a decision: how many crews to hire, what to charge, what to offer, which controls to review first.

## 6. Walk me through a project you're proud of, from problem to production.

I'd pick the assessment engine in our compliance platform at Platinum.

Here's the problem. When a cloud vendor goes for FedRAMP authorization, they write a System Security Plan, hundreds of pages explaining how they meet each NIST 800-53 control, and an assessor has to check every claim against evidence. Our platform does that first pass. But it was flagging a lot of controls as gaps when they weren't. Only 64% of its assessments matched our analysts'.

When I looked at the misses, the evidence was usually there in the documents. Retrieval just hadn't surfaced it. Different embedding models represent the same text differently, so a passage one index misses, another often finds. So I built a fallback. We embed the documents with five models into five Qdrant indexes. For each control, code retrieves from the first index and asks the LLM to judge it, with citations. If it can't tell, code re-runs the query on the next index. Only after all five do we record "insufficient evidence." Generation also falls back across GPT, Claude and Llama. Accuracy went from 64% to 92%.

Then I turned it into an agent. Code loops over every control, the LLM records each finding through a tool call, with a status and its citations, and code checks that every citation was actually retrieved. Analysts review and sign off. A review that used to take days now takes under ten minutes.

Finally, I containerized it and deployed it on AWS EKS with health checks and a CI/CD pipeline. And because our bank clients aren't assessed against FedRAMP, I worked with their compliance teams to crosswalk FFIEC and NYDFS Part 500 onto the same controls, so the same engine works for them.

## 7. How do you evaluate an LLM system and make it trustworthy?

I start by deciding what a mistake costs, because that sets the metric. For the children's chat guard, a miss, meaning an unsafe message getting through, is far worse than a false alarm. So we fixed a false-alarm budget of 5% and measured misses at that budget. I swept thresholds on a dev split, kept a separate held-out test set, and split the data so near-duplicate prompts couldn't leak between training and test. I'm also careful about what a number means: zero misses out of 210 doesn't mean the miss rate is zero. By the rule of three, it's below about 1.4% with 95% confidence.

For RAG and agents, I evaluate against human judgment, in our case the analysts' sign-offs, and I make the system show its work. Every finding has to cite chunks, and code verifies those chunks were really retrieved, so the model can't invent evidence. Output is schema-validated before anything is saved.

Then come the guardrails around the model: a safety classifier in front of it, a fail-closed policy so that if the guard is down, messages are held instead of passed through, and a human sign-off before anything reaches a client.

And once it's live, I watch how often people overrule it. At PMA, coaches confirmed or dismissed every flag, and the dismissal rate per category was exactly how we tuned the prompts between cohorts. That kind of signal shows drift before anyone complains.

## 8. Tell me about a time you explained technical work to non-technical stakeholders.

At Platinum, when we extended our platform to FFIEC and NYDFS Part 500 for bank and credit-union clients, I presented the control gaps we found to their risk leads.

The challenge was that our system thinks in NIST control IDs, like IA-2(1) or AC-17, and a risk lead doesn't. They think in their regulator's language and in consequences. So I organized the results the way they'd be examined: by NYDFS section, rolled up from the controls that map to it. Instead of saying "IA-2(1) is not satisfied," I'd frame it like this: "Section 500.12 requires multi-factor authentication for remote access. Here's what we found, here's what's missing, and here's what would close it." Every gap came with the evidence behind it, so nobody had to take the model's word for it.

That made it something they could plan from: what to fix first, and who owns it.

I did the same thing on a smaller scale at Turfco. When I presented the add-on A/B test to the owners, I didn't lead with p-values. I said: out of every hundred bookings, four more now include an add-on, and because both versions ran in the same weeks, the season can't explain it.

## 9. Tell me about a time something didn't go as planned.

At Platinum, we wanted a CPU fallback for the safety guard, so the chat app wouldn't depend on a single GPU. I fine-tuned a 3-billion-parameter mixture-of-experts guard the same way as the main one, quantized it to 8-bit GGUF with llama.cpp, from about 6 GB down to 3, and ran it on our shared CPU host.

The accuracy was great: it missed only 0.5% of harmful prompts. But the p99 latency was 10 seconds, so one check in a hundred took longer than that. For a child typing in a chat, that's broken.

So we had a real decision to make: ship a fallback that's accurate but sometimes unusable, or not ship it. We kept the guard on GPU only, and made the system fail closed: if the guard isn't available, messages are held, not passed through unchecked. For a children's app, an unchecked message is a far worse failure than a delayed one.

What I took away is that an accuracy number on its own isn't a result. You have to measure under real serving conditions, including tail latency, not just averages, and decide up front what the system does when a component fails. That's now one of the first things I settle on any project.

## 10. Have you worked with PySpark, Databricks or LangGraph?

Not in production, and I'd rather tell you exactly where I stand.

On PySpark: my largest dataset was the Santander one, 13.6 million rows, which I handled in pandas by being careful with types and memory. The operations I used there, group-bys, joins and lags per customer across months, are the same operations in the Spark DataFrame API, so the logic carries over. What I'd be learning is how Spark distributes them: partitions, shuffles, lazy evaluation. And the ALS model I benchmarked on Santander is the same algorithm Spark MLlib ships as its recommender.

On LangGraph: I haven't used it, but I've built what it formalizes. My compliance agent is a state machine in plain Python: retrieve, judge, fall back to the next index, record the finding, hand off to an analyst. In LangGraph, each of those steps is a node, the fallback is a conditional edge, and the control with its evidence is the shared state. So I'd be learning the framework, not the concept.

Databricks I'd pick up the same way. When I meet a new tool, I build something small with it first and make sure I understand what it's doing underneath, and that's what lets me get productive quickly.

## Your questions for them

- What does a typical first project look like for a junior data scientist in FS Insights & Data, and how much of it is GenAI versus classical ML?
- When you take a GenAI solution from POC to production for a bank, where does it usually get stuck: evaluation, model-risk approval, or data access?
- How do your teams evaluate and monitor LLM systems once they're live for a client?
- What would make someone stand out in their first six months here?
