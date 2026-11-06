# Platinum Business Services – Data AI Engineer (Dec 2025 – present)

## Guard threshold tuning

> Tuned the Granite Guardian LLM classifier screening every message in a children's AI chat app, exposing per-category P(yes) to sweep its threshold on a dev split, cutting test misses from 13.9% to 8.1% at <5% false alarms.

First I tuned Granite Guardian's threshold. That granite Guardian LLM is supposed to flag messages across 7 risk categories at different thresholds and mark the flag as positive as part of its prediction if it senses risky content under that category. Misses are FN(False Negatives): unsafe messages the guard let through. False alarms are false positives: safe messages it blocked. Out of the box the guard only says Yes or No, so I pulled out P(yes) for each category and swept the threshold on a dev split, cutting misses while keeping false alarms under 5%. That took test misses from 13.9% to 8.1%, but about 8% of unsafe messages still got through.

## Guard benchmarking and LoRA fine-tune

> Benchmarked Llama Guard 3 and Qwen3Guard, then LoRA fine-tuned Granite Guardian on age-banded labels for 7 risk categories, cutting misses from 13.9% to 0 of 210 on a leak-free held-out split at 5.7% false alarms.

Next we benchmarked two other open-source guards, Llama Guard 3 and Qwen3Guard, self-hosted on our own GPU. They performed about the same as Granite Guardian, which told us the problem was the policy, not the model: none of them was trained on what's unsafe for a child of a given age. So we wrote our own policy for each age bracket across 7 risk categories. We used Claude to generate example messages and draft labels, and reviewed the labels by hand. I LoRA fine-tuned Granite Guardian on that set: Hugging Face PEFT added the LoRA adapters, and TRL's SFTTrainer trained them on our Claude-drafted, hand-reviewed labels. On a leak-free held-out split it missed 0 of 210 harmful prompts, down from 13.9%, at 5.7% false alarms, just over our 5% budget.

## 8-bit GGUF CPU fallback guard

> Quantized a 3B mixture-of-experts fine-tune to 8-bit GGUF as a CPU fallback guard: it missed only 0.5% of harmful prompts, but a 10 s p99 on the shared host meant serving the guard on GPU only and failing closed.

Then I tried a CPU fallback so chat could keep running if the GPU guard went down. We took a 3B-parameter mixture-of-experts guard and fine-tuned it the same way as Granite Guardian, on our Claude-generated, hand-reviewed training set. I quantized it to 8-bit GGUF with llama.cpp, from about 6 GB in bf16 to 3 GB, and ran it on our shared CPU host. Quality held up: on the same held-out test set it missed only 0.5% of harmful prompts. But its p99 latency was 10 seconds (99% of checks finished within 10 s, so 1 in 100 took longer), too slow for a chat app where every message waits on the guard. So we kept the guard on GPU only, and if it's unavailable the app fails closed: messages are held instead of going through unchecked.

## FFIEC and NYDFS Part 500 crosswalk

> Partnered with compliance teams at bank and credit-union clients to extend our compliance platform to FFIEC and NYDFS Part 500, crosswalking each rule onto NIST 800-53 controls, and presented control gaps to their risk leads.

Banks and credit unions aren't assessed against FedRAMP. Their regulators use FFIEC examination standards, and New York-licensed institutions must also meet NYDFS Part 500, New York's cybersecurity rule. Our platform was built around NIST 800-53 controls, so instead of building a second assessment engine, we crosswalked each FFIEC and NYDFS requirement onto the 800-53 controls that cover it. For example, NYDFS 500.12 on multi-factor authentication maps to IA-2(1), IA-2(2) and AC-17. Some rules fill in a value a control leaves open, like the 72-hour incident notice in IR-6. Rules no control covers, like the annual compliance certification, became extra requirements.

The crosswalk is its own RAG step, separate from the assessment. Each rule's text is a query against the control catalog index, built from NIST's OSCAL catalog with one chunk per control. The top matching controls go to the LLM, which proposes a mapping and how fully each control covers the rule. The clients' compliance teams and I then accepted, edited or rejected each mapping, because a wrong mapping would be copied into every client's results. This runs once per framework.

For an assessment, we chunk and index the bank's own documents, its security policies, procedures and evidence, the same way as an SSP. The agent assesses the 800-53 controls the crosswalk puts in scope, and the results roll up into a status for each rule: a rule is met only when all of its mapped controls are. I presented the gaps to their risk leads in business terms: which rule is at risk, why, and what to fix first.

```text
                 crosswalk RAG                        assessment RAG
index            control catalog (~1,200 controls)    client's documents (5 indexes)
query            a rule's text, e.g. NYDFS 500.12(a)  a control's text, e.g. AC-17
LLM output       proposed mapping + coverage          finding: status + citations
decided by       me + client compliance team          analyst sign-off
runs             once per framework                   every assessment
```

## Tool-calling compliance agent

> Built its tool-calling compliance agent that searches ∼1,200 NIST 800-53 controls, pulls evidence via read-only connector tools, and drafts SSP findings for analyst sign-off, cutting reviews from days to <10 minutes.

How one assessment runs:

```text
upload once: SSP + evidence docs → chunk → embed with each of 5 models → 5 Qdrant indexes
   ↓
for each control in scope                                   (code loop)
   ↓
code: embed the query → search index 1 → top-k chunks
   ↓
code: prompt = instructions + control text + chunks → LLM
   ↓
LLM verdict
   ├─ satisfied, with enough citations       ─┐
   ├─ not satisfied, with cited evidence      ├─► LLM calls the tool to record the finding
   │                                         ─┘    (control, status, citations) → saved
   └─ can't tell (not enough evidence to cite)
          ↓
      code: same query on the next index in priority order (2 → 5),
            new chunks go into the prompt → LLM again
          ↓
      after index 5, still can't tell → recorded as insufficient evidence,
                                        flagged as a likely gap
   ↓
analyst reviews and signs off
```

When a user uploads a system's SSP and evidence documents, the platform indexes them once with each of the five embedding models. An assessment then runs as a plain code loop over every control in scope. For each control, the code does the search itself: it queries the first index, puts the top chunks into the prompt with the control text, and asks the LLM to decide. The LLM either says the control is satisfied with enough citations, says it's not satisfied with cited evidence, or says it can't tell. If it can't tell, the code re-runs the same query on the next index in priority order and asks again, up to five indexes. Once the LLM can decide, it records the finding through a tool call with the control, status and citations. If it still can't tell after the fifth index, the control is recorded as insufficient evidence and flagged as a likely gap. An analyst reviews every finding and signs off. Because the search is code, every control follows the same path, which we can audit later, and the LLM's only job is to judge the evidence and record the result. That cut a review from days to under 10 minutes.

The LLM never runs anything itself. It gets the control text, the retrieved chunks and a tool definition for recording a finding, and it answers with a tool call: the control ID, the status, the citation IDs and a short rationale. Code checks that call against a JSON schema and checks that every cited chunk was actually retrieved. A bad call goes back to the LLM as an error, and it tries again. Evidence also comes from read-only connector tools that pull the current state of the client's systems, such as user lists and MFA settings, so a finding can cite live evidence and not only uploaded documents. The connectors can only read, so the platform can never change a client's systems. The control catalog, all ~1,200 NIST 800-53 controls and enhancements, is embedded once and shared across clients.

If asked:

- Tool calling: the model only returns a tool name and JSON arguments. Code validates them, runs the function and sends the result back.
- LangGraph: I haven't used it, but my per-control loop is already that graph in plain code: a retrieve step, an LLM judge, a conditional edge back to retrieval with the next index, and a record step.
- Different vendors: GPT, Claude and Llama each format tools and tool calls differently, so a small adapter per vendor sits behind one `call_llm` function. MCP standardizes the other side, between the app and its tools, not between the app and the LLM vendor.

## RAG layer with model fallbacks

> Built its RAG layer with fallbacks across 5 embedding models and GPT, Claude, and Llama, re-running low-citation queries on the next model's index to find missed SSP evidence, raising assessment accuracy from 64% to 92%.

Where the platform fits in an audit:

```text
Vendor (system owner)          Third-party assessor (3PAO)        Authorizer
e.g. a SaaS company            e.g. Coalfire, Schellman           e.g. an agency's authorizing official
─────────────────────          ───────────────────────────        ─────────────────────────────────────
writes the SSP draft     ──►   tests each control against   ──►   reviews the assessment report and
and gathers evidence           the SSP and evidence, writes       grants or denies authorization (ATO)
                               findings in an assessment report
        ▲                                ▲
        │                                │
   our platform:                    our platform:
   checks the draft before          drafts findings per control
   submission, finds gaps early     for the assessor's analysts
```

Our compliance platform checks each NIST 800-53 control against a system's System Security Plan (SSP) and evidence documents, and decides whether the control is in place. It's used on either side of an audit: by the vendor preparing the SSP draft, or by a third-party assessor like Coalfire or Schellman auditing it. At first its answers matched our analysts only 64% of the time. Most mistakes were false gaps: the evidence was there, but worded differently from the control, so search didn't find it and the LLM had nothing to cite.

The fix was fallbacks. Each embedding model represents the same chunks differently, so for the same query each model's index returns a different set of chunks. If the first index misses the passage that proves a control, the LLM doesn't have that context and can't cite enough evidence, but the next index may well retrieve it. So I indexed the documents with five embedding models, each in its own Qdrant index, and when an answer came back with too few citations, I re-ran the query on the next model's index. Generation also fell back across GPT, Claude and Llama. That raised agreement with the analysts from 64% to 92%.

## Gap-risk classifier and GraphSAGE

> Trained a control gap-risk classifier on evidence age, finding severity, and past outcomes, then a GraphSAGE GNN over 800-53's related-control links, lifting AUC from 0.84 to 0.88.

Every assessment ends with analysts signing off on whether each control is a gap, so over time we had labels. I trained a LightGBM classifier to predict which controls were likely to be gaps before the next assessment, using evidence age, the severity of past findings and past outcomes. I split by time so that past outcomes never included the outcome being predicted. That reached an AUC of 0.84. But controls don't fail alone: related controls share owners, tools and processes, so when one is weak its neighbors often are too. NIST 800-53 lists each control's related controls, so I built a graph from those links and trained a GraphSAGE model in PyTorch Geometric on the same three features, where each control's prediction also uses its neighbors' features. That lifted AUC to 0.88. LightGBM is usually the stronger model on tabular data, so beating it suggests the neighbor information did the work. We used the scores to rank controls, so analysts reviewed the riskiest ones first and risk leads saw gaps in priority order.

## Containerized deployment on EKS

> Containerized the platform (FastAPI, Postgres, Qdrant, Ollama) and deployed it to AWS EKS with Kubernetes manifests, health checks, and a GitHub Actions CI/CD pipeline.

To ship the platform, I containerized it: our FastAPI service as our own Docker image, and Postgres, Qdrant and Ollama from their official images. I deployed it to AWS EKS with Kubernetes manifests: a Deployment for the API, StatefulSets with persistent EBS disks for Postgres and Qdrant so their data survives restarts, and Ollama inside the cluster so the Llama path never sends client documents outside our network. Health checks keep it reliable: a readiness check only sends traffic to a pod once it can reach its databases, and a liveness check restarts a pod that stops responding, so updates roll out with no downtime.

The whole picture: the cluster and its nodes are set up once from `cluster.yaml`; after that, every push to main runs the CI/CD pipeline in `deploy.yml`, which runs the tests, builds our FastAPI image and pushes it to ECR, then uses kubectl to send the manifests in `k8s/` to the cluster, and Kubernetes creates the pods on the nodes, pulls their images, and sends traffic to each new pod through its Service once the pod's readiness check passes.

kubectl is the Kubernetes command-line program, not a file. It reads the YAML files in `k8s/` and sends them to the cluster's Kubernetes API server, which EKS hosts. It changes what runs on the cluster (Deployments, pods, Services), not the nodes, which only change when someone edits `cluster.yaml`.

| File | When | What it makes happen |
|---|---|---|
| `cluster.yaml` (eksctl) | Once at setup | AWS creates the cluster: control plane, nodes, IAM roles, add-ons |
| `Dockerfile` | Every push | Packages the FastAPI app into an image, pushed to ECR |
| `.github/workflows/deploy.yml` | Every push to main | Runs the steps: test → build and push image → `kubectl apply -f k8s/` |
| `k8s/api-deployment.yaml` | Every deploy | Keeps N FastAPI pods on the new image and swaps them gradually; holds the readiness and liveness probes |
| `k8s/postgres-statefulset.yaml`, `k8s/qdrant-statefulset.yaml` | Every deploy | Database pods with their own EBS disks |
| `k8s/ollama-deployment.yaml` | Every deploy | Runs Ollama; a startup probe allows time to load the model weights |
| `k8s/services.yaml` | Every deploy | Stable internal names: `api`, `postgres`, `qdrant`, `ollama` |
| `k8s/ingress.yaml` | Every deploy | The AWS Load Balancer Controller creates an ALB, the public HTTPS entry point |
| `k8s/configmap.yaml`, `k8s/secret.yaml` | Every deploy | Settings and API keys injected into pods as environment variables |
