GenAI core: LLMs, RAG (embeddings, Qdrant, chunking, citations), tool-calling agents, LoRA/TRL fine-tuning, Hugging Face Transformers, guard classifiers, quantization (llama.cpp, GGUF, Ollama)
Classical ML: LightGBM, scikit-learn, statsmodels (seasonal regression, MAPE), k-means, ALS vs. ranker (MAP@7), threshold tuning, AUC
Deep learning: PyTorch, transfer learning with CNNs, PyTorch Geometric and GraphSAGE
Data and deployment: pandas, SQL/PostgreSQL, FastAPI, Docker, Kubernetes on EKS, GitHub Actions CI/CD
Gaps from Vishal's stack: PySpark, Databricks, LangGraph, AWS Bedrock, other vector DBs

## RAG (Retrieval-Augmented Generation)

The LLM answers from your documents, not only from what it learned in training. It has two phases.

### 1. Indexing (offline, done once per document set)

1. Documents → chunks. Split each doc into pieces of about 300–800 tokens with some overlap, e.g. one SSP section per chunk. Chunks that are too big dilute the match. Chunks that are too small lose context.
2. Chunks → embeddings. An embedding model turns each chunk into a vector, e.g. 768 floats. Similar meaning gives nearby vectors.
3. Vectors → vector DB. Store each vector in Qdrant with a payload (doc id, control id, date).  In Qdrant, a **payload** is a JSON object stored with each vector. It can be used for filtering along with similarity search for narrowing the scope.

Qdrant builds an **HNSW index** for fast approximate nearest-neighbor search.

**HNSW** (Hierarchical Navigable Small World)** is a graph built on top of the embeddings in the vector space, so a search can find its way to the nearest vectors without checking every one.

- Built: each vector is a node linked to its `M` nearest neighbors, where "near" uses the collection's metric, e.g. cosine. Each node also gets a random top layer. Higher layers have fewer nodes and longer links, and layer 0 has every node.
- Search: start at the top layer's entry point and hop to the neighbor closest to the query. When no neighbor is closer, drop a layer and repeat. On layer 0, keep `ef`(Exploration Factor) candidates and return the top-k (which is lesser than equal to `ef`).
- Trade-offs: about O(log n) per search. It's approximate, so it can miss the true nearest vector. A higher M or ef improves recall but costs more memory and time.
- Used in Qdrant, pgvector, FAISS and Elasticsearch.

### 2. Query time

1. The question is embedded with the same embedding model. Vectors from different embedding models live in different spaces and can't be compared.
2. Search: Qdrant returns the top-k closest chunks by cosine similarity, optionally filtered by payload, e.g. `framework = "NIST 800-53"`.
3. Optional rerank: a cross-encoder rescores those k chunks against the question.
4. Prompt: system instruction +  User Query + the retrieved chunks, e.g. "Answer only from the context, cite chunk ids."
5. The LLM generates an answer with citations, and you check that the cited chunks really support it.
