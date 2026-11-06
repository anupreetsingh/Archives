## What a Transformer Is

A **transformer** is a neural network that uses attention to build contextual representations of a sequence. For text, the sequence consists of **tokens**, which can represent words, parts of words, or punctuation. **Attention** lets each token draw information from other permitted positions in the sequence; which positions are permitted depends on the architecture.

For a text-generating model, the flow from start to end is:

```text
Input text
    ↓ tokenize, embed, add position
Token vectors X
    ↓ repeated Transformer blocks (attention + MLP)
Contextual representations
    ↓ vocabulary projection + softmax
Probabilities for the next token
    ↓ choose one, append it, repeat
Generated text
```

The sections below follow this flow: how text becomes vectors, how attention works, what one block does, how the three architecture families combine these pieces, and how a decoder-only LLM turns its final vectors into text.

## From Text to Vectors

Suppose the input is "The cat sat". Before the first layer, each token gets a starting vector in three steps:

1. Tokenize: the tokenizer splits the text into tokens and maps each one to an integer ID from a fixed vocabulary, e.g. `"The cat sat"` → `[464, 3797, 3332]`. GPT-2's vocabulary has 50,257 tokens.
2. Look up the embedding: each ID selects one row of a learned **token embedding matrix** $W_E$ of shape vocabulary size × $d_{\text{model}}$, e.g. 50,257 × 768 in GPT-2. $d_{\text{model}}$ is the width of every token vector inside the model, e.g. 768.
3. Add position: attention compares tokens by their content, not by where they sit, so order has to be added to the vectors. GPT-2 adds a learned position embedding $P_i$ for position $i$ (0, 1, 2, ...). Llama instead uses RoPE (rotary position embedding), which rotates $Q$ and $K$ by an angle that depends on position, so $Q \cdot K$ reflects how far apart two tokens are.

For GPT-2:

$$
X^{(0)}_i = W_E[\text{id}_i] + P_i
$$

The vectors for the whole sequence are stacked as the rows of a matrix:

$$
X =
\begin{bmatrix}
X_{\text{The}} \\
X_{\text{cat}} \\
X_{\text{sat}}
\end{bmatrix}
$$

With $n$ tokens, $X$ is $n \times d_{\text{model}}$, e.g. 3 × 768. In general, $X$ is the token's current representation entering a Transformer layer: $X^{(0)}$ for the first layer, and the previous layer's output after that.

## Attention

### Query, Key, and Value

Each attention head has three learned matrices, $W_Q$, $W_K$ and $W_V$, each $d_{\text{model}} \times d_k$, where $d_k$ is the per-head width, e.g. 768 × 64. From the current representation $X$, the model computes:

$$
Q = XW_Q, \qquad K = XW_K, \qquad V = XW_V
$$

The same three matrices are applied to every token; only the row of $X$ differs. For `"sat"`, $Q_{\text{sat}} = X_{\text{sat}}W_Q$, and likewise for $K_{\text{sat}}$ and $V_{\text{sat}}$. Each of $Q$, $K$ and $V$ is $n \times d_k$, e.g. 3 × 64.

$X$ is not $Q + K + V$. $Q$, $K$ and $V$ are three separate projections created from $X$:

- Query $Q$: what information am I looking for?
- Key $K$: what kind of information do I contain / how should others match me?
- Value $V$: what information should I contribute if I am relevant?

### Attention Scores

To compute attention for `"sat"` in "The cat sat", its query is compared with the key of every token it is allowed to see (here all three; see Masks below):

$$
Q_{\text{sat}} \cdot K_{\text{The}}, \qquad
Q_{\text{sat}} \cdot K_{\text{cat}}, \qquad
Q_{\text{sat}} \cdot K_{\text{sat}}
$$

These dot products tell us how relevant each token is to `"sat"`. For all tokens at once, $QK^T$ is an $n \times n$ matrix: row $i$ holds token $i$'s scores against every token, e.g. 3 × 3 for "The cat sat".

The scores are scaled and passed through softmax:

$$
\text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)
$$

Dividing by $\sqrt{d_k}$ keeps the dot products from becoming too large when the key/query dimensionality is large. A dot product adds up $d_k$ products, so its spread grows with $d_k$ (about $\sqrt{d_k}$ when the entries have variance 1). With $d_k = 64$, raw scores could look like $[2, 24, 5]$. Softmax of that is almost one-hot, $[0.00, 1.00, 0.00]$, and gradients through a saturated softmax are near zero, so $W_Q$ and $W_K$ barely learn. Dividing by $\sqrt{64} = 8$ gives $[0.25, 3, 0.625]$, which softmax turns into about $[0.06, 0.86, 0.08]$, still peaked but with usable gradients.

Softmax turns each row of scores into attention weights that sum to 1. For example, $[0.1,\ 0.7,\ 0.2]$ for `"sat"` could mean:

- `"The"`: 0.1
- `"cat"`: 0.7
- `"sat"`: 0.2

### Attention Output: $Z$

The weights are used to take a weighted combination of the value vectors:

$$
Z_{\text{sat}} = 0.1V_{\text{The}} + 0.7V_{\text{cat}} + 0.2V_{\text{sat}}
$$

$Z_{\text{sat}}$ is simply the output of the attention operation for `"sat"`. It is not a fourth learned representation like $Q$, $K$ or $V$, and the symbol is just notation: it could be called $Z$, $A$, $O$ or `attention_output`. The full equation is:

$$
\boxed{
Z = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
}
$$

$Z$ has one row per token, each $d_k$ wide, e.g. 3 × 64 per head. A useful interpretation:

- $Q$ and $K$ decide where to look.
- $V$ contains the retrievable information.
- $Z$ is the information actually retrieved.

$Z$ does not replace $V_{\text{sat}}$. $V_{\text{sat}}$ is one of the value vectors used in the calculation, while $Z_{\text{sat}}$ is a weighted mixture of several of them. Attention does not update $V_{\text{sat}}$; its output is added to the token's representation, as described in The Transformer Block below.

### Masks: Which Tokens Can Attend to Which

It is called **self-attention** when the queries, keys and values all come from the same sequence. The architectures differ in which positions each query may see:

- **Bidirectional self-attention** (encoders): no mask, so every token attends to tokens both before and after it.
- **Causal self-attention** (decoders, GPT): a token attends only to itself and earlier tokens.
- **Cross-attention** (encoder–decoder): queries come from the decoder while keys and values come from the encoder's output, so one sequence reads from another.

For "The cat sat on the mat", causal attention at `"sat"` can see "The", "cat" and "sat", but not "on", "the" or "mat":

```text
The   cat   sat   on   the   mat
 ✓     ✓     ✓     ✗    ✗     ✗
```

In the computation, this is a mask $M$ added to the scores before softmax. Future positions get $-\infty$, and since $e^{-\infty} = 0$, softmax gives them weight 0:

```text
              keys:  The    cat    sat
query The         [  s11    -∞     -∞  ]
query cat         [  s21    s22    -∞  ]
query sat         [  s31    s32    s33 ]
```

$$
Z = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}} + M\right)V,
\qquad
M_{ij} =
\begin{cases}
0 & j \le i \\
-\infty & j > i
\end{cases}
$$

The causal restriction is what allows GPT to operate as an **autoregressive** model: predict the next token using only the tokens that came before it.

### Multi-Head Attention

A Transformer layer does not have just one attention operation; it has multiple attention heads. Each head has its own learned matrices $W_Q^{(h)}$, $W_K^{(h)}$ and $W_V^{(h)}$, so it creates its own $Q^{(h)}$, $K^{(h)}$ and $V^{(h)}$ and computes its own output.

Different heads can learn to focus on different types of relationships. For example, one head might become useful for:

- subject-verb relationships
- pronoun references
- nearby-token relationships
- syntax
- long-range dependencies
- semantic relationships

This does not mean every head has a clean human-readable purpose, but different heads can learn different patterns.

The outputs of all heads are combined:

$$
\text{MultiHead}(Q,K,V)
=
\text{Concat}(\text{head}_1,\ldots,\text{head}_h)\,W_O
$$

Each head works in a smaller space, $d_k = d_{\text{model}} / h$, e.g. GPT-2 small has 12 heads × 64 = 768, so 12 heads cost about the same as one full-width head. Concatenating the 12 outputs (each $n \times 64$) gives back $n \times 768$, and $W_O$ ($d_{\text{model}} \times d_{\text{model}}$) mixes the heads' results.

## The Transformer Block

Every architecture below is built by stacking the same kind of block: attention and a feed-forward network, together with residual connections and normalization. A GPT-style block runs these steps, shown for `"sat"`:

1. Normalize: LayerNorm rescales each token vector to mean 0 and variance 1, then applies a learned scale and shift. Llama uses RMSNorm, a simpler variant.
2. Attend: multi-head attention runs on the normalized vectors; call its output $\text{MHA}$.
3. Add (residual connection): the attention output is added to the vector that came in, $X'_{\text{sat}} = X_{\text{sat}} + \text{MHA}(\text{LN}(X))_{\text{sat}}$. Nothing is overwritten; context is added on top.
4. Normalize again and run the MLP (feed-forward network) on each token separately: it widens the vector to $4 \times d_{\text{model}}$ (e.g. 768 → 3,072), applies an activation such as GELU, and projects back to $d_{\text{model}}$.
5. Add again: $X^{(l+1)}_{\text{sat}} = X'_{\text{sat}} + \text{MLP}(\text{LN}(X'_{\text{sat}}))$. This richer representation is passed to the next layer.

Attention is the only step where tokens exchange information; the MLP works on each token's vector alone. The running vector that each step adds into is often called the residual stream. $V_{\text{sat}}$ itself is not kept after the layer, except in the KV cache (see KV Cache below). The decoder blocks of an encoder–decoder model add a cross-attention step between self-attention and the MLP.

### Stacking Layers

A Transformer contains many layers, each with its own weights, e.g. GPT-2 small has 12 and GPT-3 has 96. Each layer receives the representations produced by the previous one:

$$
X^{(0)} \rightarrow X^{(1)} \rightarrow X^{(2)} \rightarrow \cdots \rightarrow X^{(L)}
$$

At every layer, fresh $Q$, $K$ and $V$ vectors are created from the representations entering that layer. For layer $l$ and head $h$:

$$
Q^{(l,h)} = X^{(l)}W_Q^{(l,h)}, \qquad
K^{(l,h)} = X^{(l)}W_K^{(l,h)}, \qquad
V^{(l,h)} = X^{(l)}W_V^{(l,h)}
$$

So each subsequent layer works with representations that are already more contextual than before. Earlier layers can capture simpler patterns, while later layers can build on them to represent increasingly rich and complex relationships.

### What Attention Is Really Doing

Attention itself does not directly generate the next token. Its job is to help build contextual representations of the tokens.

In "The cat sat", the representation of `"sat"` may begin as something mostly associated with the concept of sitting. After attention and several Transformer layers, it can contain information related to:

- `"sat"` is an action
- `"cat"` is the subject
- `"The"` modifies `"cat"`
- the sequence so far is `"The cat sat"`
- patterns about what is likely to follow this phrase

So attention is used to propagate and combine contextual information throughout the Transformer.

## Types of Transformer Architectures

The three main architectural families are **encoder-only**, **encoder–decoder**, and **decoder-only**. All are built from the blocks above; they differ in which blocks they use, which tokens can attend to one another (the masks above), and how they produce an output. Their typical training objectives are described below, but an architecture does not require one particular objective.

### Encoder-Only Architecture

An encoder-only transformer contains a stack of **encoder blocks** that turns an input sequence into contextual representations, usually one vector per input token.

Each block uses bidirectional self-attention: a token can attend to tokens both before and after it in the input. This lets the model interpret each token using the surrounding input as a whole.

These representations can feed a **task-specific output head** (a layer or small network that converts them into predictions).

For example:

- A classification head can use a sequence-level representation to predict sentiment.
- A token-classification head can assign a label to each token.

```text
Input: "The movie was excellent."
                    ↓
Encoder blocks: bidirectional self-attention + feed-forward networks
                    ↓
Contextual representations of the input tokens
                    ↓
            Classification head
                    ↓
            Sentiment: positive

Example pretraining task:
"The movie was [MASK]." → predict "excellent" at the masked position
```

A common pretraining objective is **masked language modeling**: hide selected input tokens and train the model to recover them using the visible context on both sides. The same encoder can then be adapted to downstream tasks using suitable training data and an output head.

**Typical uses:** Text classification, sentiment analysis, named-entity recognition, and extractive question answering, where the answer is selected from the input. Encoders trained for similarity or retrieval also produce useful representations for semantic search.

**Examples:** BERT and RoBERTa.

Encoder-only models are primarily used to represent and analyze an available input. Predicting missing tokens does not, by itself, give them the standard left-to-right generation process used by autoregressive decoders.

### Encoder–Decoder Architecture

An encoder–decoder transformer contains two stacks: an **encoder** that represents a source sequence and a **decoder** that generates a target sequence using those representations. This is the architecture of the original transformer and is commonly called a **sequence-to-sequence** model.

The encoder block works as described in the encoder section above. The decoder block here contains two attention operations before its feed-forward network:

- Causal self-attention: Each target position can attend to itself and earlier target positions, while a mask blocks later positions. The representation at that position is used to predict the next target token.
- Cross-attention: The decoder attends to the encoder's output representations. Its queries come from the decoder, while its keys and values come from the encoder. This lets each generation step retrieve relevant information from the source sequence.

The encoder therefore makes the source available as a sequence of contextual vectors; it does not need to compress the entire input into one vector. The target can have a different length from the source.

```text
Source: "The movie was excellent."
                    ↓
Encoder → contextual source representations
                    ↓ cross-attention at each generation step
Decoder
  <start>                         → "Le"
  <start> Le                      → "film"
  <start> Le film                 → "était"
  <start> Le film était           → "excellent"
  <start> Le film était excellent → "."
  <start> Le film était excellent. → <end>

Target: "Le film était excellent."
```

The example shows words for readability; actual generation proceeds in tokens.

During typical training, the decoder receives the correct target sequence shifted by one position and learns to predict the next target token. This is **teacher forcing**. The causal mask prevents access to the answer at future positions. During generation, the model instead feeds its own generated tokens back into the decoder, continuing until a stopping condition is reached.

**Typical uses:** Translation, summarization, and other tasks that transform a source sequence into a target sequence. Speech recognition can use this arrangement with an encoder designed to process audio features.

**Examples:** The original Transformer, T5, and BART.

### Decoder-Only Architecture

A decoder-only transformer contains a single stack of blocks using causal self-attention. In the standard text-only architecture, there is no separate encoder and no cross-attention to encoder outputs. The prompt and generated continuation form one sequence processed by the same stack.

The model performs autoregressive generation: it predicts a distribution over the next token from the available prefix, a token is selected, and that token is appended before the next prediction.

```text
Prompt: Translate to French: "The movie was excellent."
        Translation:

Prompt                              → predict "Le"
Prompt + Le                         → predict "film"
Prompt + Le film                    → predict "était"
Prompt + Le film était              → predict "excellent"
Prompt + Le film était excellent    → predict "."
Prompt + Le film était excellent.   → predict an end token
```

As in the previous example, words stand in for tokens. Generated tokens can attend to the preceding prompt and continuation through self-attention. There is no separate source representation supplied through cross-attention.

The usual pretraining objective is **next-token prediction**, also called causal language modeling. At each position, the model learns to predict the following token (see Training vs Generation below). Additional instruction tuning can train it to respond to requests expressed in the prompt.

**Typical uses:** Text completion, conversational assistants, code generation, and prompted tasks such as summarization and translation. The translation example shows that task capabilities overlap across architecture families.

**Examples:** GPT-style language models and Llama.

The next section follows a decoder-only model from its final layer to generated text.

## How a Decoder-Only LLM Generates Text

### From the Final Layer to the Last Position

After the final layer, there is a contextual representation for every position, $X_{\text{The}}^{(L)}$, $X_{\text{cat}}^{(L)}$ and $X_{\text{sat}}^{(L)}$. For next-token generation, GPT uses only the last position's representation (GPT-2 and Llama apply one final normalization to it first):

$$
h_{\text{last}} = X_{\text{sat}}^{(L)}
$$

The model does not now create a query and compare it against keys for every vocabulary token. $Q$, $K$ and $V$ are used for attention between positions in the current sequence; next-token prediction uses a different operation.

### Vocabulary Projection

The final hidden representation of the last token is multiplied by a learned vocabulary output matrix:

$$
\text{logits} = h_{\text{last}}W_{\text{vocab}}
$$

$W_{\text{vocab}}$ is $d_{\text{model}} \times$ vocabulary size, e.g. 768 × 50,257 in GPT-2, so a vocabulary of 100,000 tokens produces 100,000 scores. Conceptually, this compares $h_{\text{last}}$ with one learned output vector per vocabulary token: $h_{\text{last}} \cdot w_{\text{on}}$, $h_{\text{last}} \cdot w_{\text{down}}$, $h_{\text{last}} \cdot w_{\text{the}}$, and so on. Many models tie this matrix to the input embedding, $W_{\text{vocab}} = W_E^T$ (GPT-2 does), so $w_{\text{on}}$ is the same as the embedding of `on`.

These scores are called **logits**. For example:

| Candidate token | Logit |
|---|---:|
| `on` | 9.2 |
| `down` | 7.4 |
| `quietly` | 5.8 |
| `banana` | -2.1 |

Softmax converts the logits into a probability distribution:

$$
P(\text{next token}) = \text{softmax}(\text{logits})
$$

For example, $P(\text{on}) = 0.48$, $P(\text{down}) = 0.22$, $P(\text{quietly}) = 0.08$.

### Decoding Strategies

A decoding strategy then selects the next token. It does not always have to choose the token with the highest probability. Using the probabilities above:

1. Greedy: always take the top token, here `on`. The same prompt gives the same output, but text can get repetitive.
2. Temperature: divide the logits by $T$ before softmax, $\text{softmax}(\text{logits}/T)$, then sample. $T = 0.5$ sharpens toward `on`; $T = 1.5$ flattens so `down` and `quietly` come up more often; $T \to 0$ becomes greedy.
3. Top-k: keep only the $k$ highest-probability tokens (e.g. $k = 50$), renormalize so they sum to 1, then sample.
4. Top-p (nucleus): keep the smallest set of top tokens whose probabilities add up to at least $p$, renormalize, then sample. With $p = 0.7$, `on` (0.48) + `down` (0.22) = 0.70, so only those two remain, at 0.69 and 0.31.

These are often combined, e.g. temperature 0.7 with top-p 0.9.

### Two Different Softmax Operations

It is important not to confuse the two softmax operations:

- Attention softmax, $\text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)$: weights over token positions in the context. It answers: which previous tokens should this token pay attention to?
- Vocabulary softmax, $\text{softmax}(h_{\text{last}}W_{\text{vocab}})$: probabilities over possible vocabulary tokens. It answers: what token should come next?

### Example: "What do you know about Albert Einstein?"

Suppose the user enters "What do you know about Albert Einstein?". The text is tokenized first, and the last token may not literally be `"Einstein"`:

- `"Einstein"` might be split into multiple tokens.
- Punctuation such as `"?"` may be its own token.

In a chat model, the text is also wrapped in a chat template before tokenization, with special tokens marking who is speaking, e.g.:

```text
<|user|>What do you know about Albert Einstein?<|end|><|assistant|>
```

Token names vary by model. Because the template ends with the assistant marker, the real last token is that marker rather than `"?"`, and it signals that the reply starts here.

The entire prompt is processed through every Transformer layer. The representation of the last position contains information from the whole preceding prompt because of causal attention across the layers. That is $h_{\text{last}}$, and:

$$
h_{\text{last}}
\rightarrow
W_{\text{vocab}}
\rightarrow
\text{logits}
\rightarrow
\text{softmax}
\rightarrow
P(\text{next token})
$$

The selected token becomes the first generated token of the assistant's response. It is appended, and the model predicts again:

```text
Prompt                          → Albert
Prompt + Albert                 → Einstein
Prompt + Albert Einstein        → was
Prompt + Albert Einstein was    → a
...
```

Generation stops when the model picks an end-of-turn token (e.g. `<|end|>`) or reaches a maximum length (e.g. `max_tokens = 1024`).

### The Generation Loop

Each generated token takes one full pass:

```text
Prompt
    ↓
All Transformer layers
    ↓
Final representation of the last token position
    ↓
Vocabulary logits
    ↓
Softmax probabilities
    ↓
Choose next token
    ↓
Append it, then repeat until an end token or the length limit
```

### KV Cache

Conceptually, it is useful to imagine the whole sequence being processed again after every generated token. In practice, modern LLM inference is optimized using a **KV cache**: the model stores the previously computed key and value vectors for earlier tokens, so a new token does not need to recompute them from scratch. This makes autoregressive generation much faster.

$$
\text{Conceptually: old sequence + new token} \rightarrow \text{Transformer again}
$$

$$
\text{Computationally: reuse old K/V} + \text{compute new token's states}
$$

#### Why K and V, but Not Q

Because of the causal mask, earlier tokens never attend to later ones, so appending a token does not change any earlier token's $Q$, $K$, $V$ or outputs in any layer. The new token's query is compared with every earlier key and mixes every earlier value, so $K$ and $V$ are needed again at every step. Earlier queries were only used to compute those earlier tokens' outputs, which are already done, so they are not kept.

#### Prefill and Decode

1. Prefill: the whole prompt goes through all layers in parallel, filling the cache with $K$ and $V$ for every prompt token, in every layer and head.
2. Decode: each step sends only the newest token through the layers. In each layer it computes its own $Q$, $K$, $V$, appends its $K$ and $V$ to the cache, and attends with its $Q$ over all cached keys and values.

#### Cost

The cache grows with every token: 2 ($K$ and $V$) × layers × heads × $d_k$ × tokens × bytes per number. For GPT-2 small at 1,024 tokens in 16-bit: 2 × 12 × 12 × 64 × 1,024 × 2 bytes ≈ 38 MB per sequence. Models such as Llama 3 shrink this with grouped-query attention, where several query heads share one $K$/$V$ head.

Attention scores every token against every earlier token, so the score matrix is $n \times n$ and that work grows with $n^2$: doubling the prompt roughly quadruples it during prefill. Together with the positions seen in training, this cost is why models have a fixed context window, the maximum number of tokens they can attend over, e.g. 1,024 for GPT-2.

## Training vs Generation

During training the whole sequence is known in advance, so causal attention does not require processing one token at a time. One forward pass computes logits at every position, not just the last, and predictions at all positions are computed in parallel under the causal mask. The target at each position is the token that follows it:

```text
Position:  The   cat   sat   on
Target:    cat   sat   on    the
```

The loss is cross-entropy, $-\log P(\text{correct next token})$, averaged over positions. E.g. if at position `cat` the model gives $P(\text{sat}) = 0.3$, the loss there is $-\ln 0.3 \approx 1.20$; at $P = 0.9$ it would be about 0.105. Backpropagation then adjusts every learned matrix: $W_E$, every $W_Q$, $W_K$, $W_V$, $W_O$, the MLP weights, and $W_{\text{vocab}}$.

The causal mask is what makes this valid: position `cat` cannot see `sat`, so it cannot copy the answer.

Standard autoregressive generation, in contrast, is sequential because later output tokens depend on earlier generated tokens. This training-versus-generation distinction also applies to autoregressive encoder–decoder models, where teacher forcing plays the same role.

## Summary

> Attention lets tokens gather contextual information from previous tokens; repeated attention across many heads and layers builds a rich representation of the sequence, and the final representation of the last token position is projected into vocabulary probabilities to generate the next token, after which the process repeats.

### Inside the Transformer

Input embedding:

$$
X^{(0)}_i = W_E[\text{id}_i] + P_i
$$

Create Q, K, V:

$$
Q = XW_Q, \qquad K = XW_K, \qquad V = XW_V
$$

Causal attention:

$$
Z = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}} + M\right)V
$$

One block:

$$
X' = X^{(l)} + \text{MHA}(\text{LN}(X^{(l)})), \qquad
X^{(l+1)} = X' + \text{MLP}(\text{LN}(X'))
$$

Across layers:

$$
X^{(0)} \rightarrow X^{(1)} \rightarrow \cdots \rightarrow X^{(L)}
$$

### At the End of the Transformer

Final-token representation:

$$
h_{\text{last}} = X_{\text{last}}^{(L)}
$$

Vocabulary logits and next-token probabilities:

$$
\text{logits} = h_{\text{last}}W_{\text{vocab}}, \qquad
P(\text{next token}) = \text{softmax}(\text{logits})
$$

Generation:

$$
\text{Prompt}
\rightarrow
\text{next token}
\rightarrow
\text{append}
\rightarrow
\text{next token}
\rightarrow
\cdots
$$
