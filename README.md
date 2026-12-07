# MEIR: A Metadata-Enriched Intermediate Representation for Token-Efficient LLM Code Generation

**Mohau Sebiloane**
Whitworth University, Department of Computer Science
CS 470W: Software Engineering
Rough Draft, December 2026

> **Draft status.** Sections 1–4 are mostly complete. Sections 5–7 are started.
> Notes marked **[TODO]** show where material still has to be written or checked.
> Citations use the numbering from Assignment B. References [19]–[23] are new and still need to be checked against the original sources.

---

## Abstract

Large language models (LLMs) now write and edit a large share of new source code, and every token they read or write costs time, memory and money. Plain source text spends many of those tokens on material that a program's syntax tree already determines: braces, semicolons, keywords, indentation, and long identifiers that a subword tokenizer splits into several pieces. Editing also usually requires the model to rewrite whole spans of code. This paper presents MEIR, a *Metadata-Enriched Intermediate Representation*, for a small Dart-compatible language called Bumi. MEIR has two layers. MEIR-S, a JSON storage format, keeps the full abstract syntax tree (AST), natural-language intent ("prompts") attached to nodes, and a *lost-identifier map* that records the names, constants and source positions that compilation to bytecode discards. MEIR-T is a compact token stream for the model. It encodes the tree in fixed-arity prefix notation, replaces identifiers with single-token placeholders, never writes node IDs, and addresses edits by preorder position. This paper proves that MEIR-T decodes uniquely and gives a linear-time validity check that also supports grammar-constrained decoding. On a 72-node sample measured with the Qwen2.5-Coder tokenizer, MEIR-T needs 32–47% fewer input tokens than Dart source and about 9× fewer output tokens for a small edit. The analysis also finds where the approach stops paying off: without added vocabulary tokens, with explicit node IDs, or with dense statement-level prompts, MEIR-T costs more than source. Experiments that check whether a fine-tuned model keeps its accuracy on MEIR-T remain future work.

---

## 1. Introduction

Code-generating language models such as Codex [5] and Qwen2.5-Coder [9] read and write programs as plain text. A tokenizer, usually based on byte-pair encoding (BPE) [16], first splits that text into *tokens*, the units the model actually processes. A model's context window, its running cost and its latency all scale with the number of tokens, so the way a program is written down directly affects what working with it costs.

Source code designed for human readers carries a lot of redundancy for a model. The statement

```dart
for (var k = 2; k <= n; k = k + 1) { result = result * k; }
```

contains parentheses, braces and semicolons whose only job is to show the tree structure that a parser recovers anyway. Descriptive names such as `accumulatedTotal` help a human reader but cost several tokens each time they appear. When a model needs to change the `2` to a `1`, common practice asks it either to regenerate the whole function or to emit a search-and-replace pair that repeats the surrounding text.

Earlier work has shown that models benefit from seeing a program's structure rather than a flat string [2, 3, 8, 12, 18]. Most of that work, however, *adds* structure alongside source text, which increases token counts, or compresses the tree into a vector that a model cannot write back out. Few designs ask the reverse question: **can a structured encoding of the program replace the source text entirely, so that a model reads and writes fewer tokens?**

This paper approaches that question through a concrete system:

1. **Bumi**, a small language defined as a strict subset of Dart. It compiles through flex and bison [1, 19] to bytecode for a small stack virtual machine (VM).
2. **MEIR**, an intermediate representation that the Bumi compiler emits next to the bytecode. Its storage layer (MEIR-S) keeps everything compilation would otherwise throw away. Its token layer (MEIR-T) gives a model a compact view of the same tree.

The contributions of this paper are:

- **A design** for a two-layer intermediate representation that pairs an AST with natural-language intent and a lost-identifier map (Section 3).
- **A token encoding**, MEIR-T, with a proof of unique decoding and a linear-time validity check that also serves as a grammar mask for constrained decoding (Section 3.5).
- **A token-cost analysis** that measures MEIR-T against Dart source, S-expressions and JSON, and works out the break-even point at which added metadata cancels the savings (Section 4).
- **An evaluation plan** for training a small model on five tasks over MEIR, with automatic checking by compiling and running its output (Section 5).

The work deliberately stops short of claiming that MEIR makes models *better* at writing code. Fewer tokens only help if the model stays accurate, and Section 6 treats that as the main open question.

---

## 2. Background and Related Work

This section covers the background that a reader with a general computer science education needs for the rest of the paper, and places MEIR among earlier work.

### 2.1 Compilers and Intermediate Representations

A compiler turns source text into an executable form through a series of passes [1]. A *lexer* groups characters into tokens such as keywords, identifiers and literals. A *parser* checks those tokens against a context-free grammar and builds an *abstract syntax tree* (AST), a tree whose nodes stand for constructs like loops, assignments and operators, without the punctuation that only served to mark structure. Tools such as lex/flex and yacc/bison generate lexers and LALR(1) parsers from compact specifications [1, 19].

Later passes *resolve* each name to its declaration, check types, *fold* constant expressions into literal values, and finally *lower* the tree into instructions for a target machine. Each step after parsing discards information. A stack-based VM, for example, refers to local variables by numeric slot (`LOAD 2`) and to functions by numeric ID (`CALL 0`), so the names `total` and `sumTo` no longer exist in the bytecode. A named constant such as `limit` becomes an anonymous `PUSH_INT 10`. Debuggers solve the reverse problem with side tables such as source maps that link instructions back to source locations. MEIR keeps the same kind of information but makes it available to a language model as well.

An *intermediate representation* (IR) is any form a program takes between source and target [1]. MEIR acts as an IR in this sense, but it serves a model rather than an optimizer. MEIR therefore keeps the tree high-level and close to the source instead of moving toward the machine.

### 2.2 Tokenization

Modern LLM tokenizers build their vocabulary with byte-pair encoding (BPE) [16]. BPE starts from single bytes and repeatedly merges the most frequent adjacent pair into a new token until the vocabulary reaches a target size, often 100,000–150,000 entries. Common English words and common code fragments (`return`, ` int`) become single tokens, while rare strings such as `multiplierIndex` split into several pieces.

Two consequences matter for this paper. First, a token that a tokenizer has never seen (for example `^Blk3`) splits into several common pieces (`^`, `Bl`, `k`, `3`), so a new notation can cost *more* tokens than the familiar one it replaces. Second, most tokenizer libraries allow new whole tokens to be added to the vocabulary, but the model then needs training to learn embeddings for them. Both effects show up in the measurements in Section 4.

### 2.3 Structured Representations of Code for Machine Learning

A line of research shows that models do better when they see program structure. code2vec [3] breaks an AST into *path-contexts* (two leaves and the tree path between them) and combines them into a single vector; it predicts a method's name from its body. code2seq [2] extends this to an encoder-decoder that generates sequences, such as summaries, from AST paths. Both use structure only as *input*: neither can produce a tree.

Yin and Neubig [18] generate Python from natural language as a sequence of grammar actions: at each step the model either applies a production rule or emits a terminal token. The output therefore always forms a valid tree. MEIR-T follows the same idea, "generate the tree, not the text," but turns each production into a single vocabulary token so an ordinary decoder-only model can emit it.

SPT-Code [12] pre-trains a transformer on three aligned inputs per method: code tokens, a linearized AST, and a natural-language description. AST-T5 [8] keeps the standard T5 architecture but splits and masks code along AST boundaries during pre-training. Both show that an unmodified transformer can learn from serialized trees. SPT-Code, though, places the AST *next to* the code, which multiplies the input length. MEIR-T instead *replaces* the source, aiming to reduce the input length.

### 2.4 Large Language Models for Code and How to Adapt Them

Codex [5] showed that a GPT model fine-tuned on public GitHub code can write working Python from docstrings. The same paper introduced HumanEval and the *pass@k* metric: the probability that at least one of *k* sampled programs passes a problem's unit tests. pass@k judges code by whether it runs correctly, not by how closely it resembles a reference text, and MEIR's evaluation adopts it.

Qwen2.5-Coder [9] provides open code models from 0.5B to 32B parameters, all sharing one BPE tokenizer. The smallest member fits on a consumer GPU, which makes it the planned base model and the tokenizer used for every measurement in this paper.

A model can learn a new task in three broad ways. *In-context learning* [4] places instructions and examples in the prompt and leaves the weights untouched; it works well for large models but spends prompt tokens on every call. *Fine-tuning* updates the weights. *Parameter-efficient* methods such as LoRA [20] train only small low-rank matrices added to the frozen model, and QLoRA [21] also stores the frozen weights in 4-bit precision, so that a model with about a billion parameters can be fine-tuned on a GPU with 6 GB of memory. Between these extremes, Training-Free GRPO [22] adapts the group-relative policy optimization of [23] without changing weights: it keeps a growing library of natural-language "experiences" in the prompt. Grammar prompting [17] puts a short grammar of a domain-specific language in the prompt and shows that this helps models write languages they rarely saw in training.

**[TODO]** Add one or two sentences on why MEIR-T, a notation no pretrained model has seen, sits between these options. Section 6 has a first version.

### 2.5 Constrained Decoding

A language model produces output one token at a time by sampling from a probability distribution over its whole vocabulary. *Constrained decoding* removes, before sampling, every token that would make the output invalid. PICARD [15] runs an incremental SQL parser alongside beam search and rejects tokens that break the grammar. It raised fine-tuned text-to-SQL models to state-of-the-art accuracy with no retraining. Synchromesh [13] extends the idea to semantic rules, for example only allowing names that are in scope. MEIR-T was designed so that the same check becomes very cheap (Section 3.5).

### 2.6 Recovering Identifier Names

When MEIR-T replaces names with placeholders, something has to put meaningful names back. Earlier work addresses the same problem for minified and decompiled code. JSNice [14] predicts names and types for minified JavaScript from a dependency network of program elements, recovering 63% of names. DIRE [11] reads both the token sequence and the AST of decompiled C and recovers 74.3% of original variable names. DIRTY [6], a transformer, predicts both names and types. All three build training data the same way MEIR can: compile real code, keep the original names as labels, and train a model to restore them.

### 2.7 Representing Code Edits

GumTree [7] computes edit scripts between two versions of a program at the AST level, using insert, delete, update and move actions on tree nodes instead of text lines. MEIR's edit operations (`^Replace`, `^Insert`, `^Delete`) follow the same model. GumTree also offers a way to generate training data for editing tasks from before-and-after pairs of real code.

---

## 3. The Design of Bumi and MEIR

This section describes the language, the compiler pipeline, and the two layers of MEIR. The central claim of the design: **the tree, plus a small side table, carries everything the source text carries, so a model can work on a much shorter description without losing anything that `restore` cannot put back.**

### 3.1 Bumi: a Strict Subset of Dart

Bumi v0.1 ("Bumi core") supports `int`, `bool` and `void` types; `var`, `final`, `const` and typed declarations; top-level functions with positional parameters; `if`/`else`, `while`, `for` and `return`; integer arithmetic, comparisons and logical operators; assignment; function calls; and comments. Classes, generics, strings, lists, closures and asynchronous code fall outside v0.1.

The language obeys one rule: **every valid Bumi program also forms a valid Dart program.** Bumi may reject Dart programs, but never the reverse. This rule gives the project two things at no cost:

- **A test oracle.** Running `dart analyze` and `dart run` on a Bumi test file checks the Bumi compiler and VM against an independent, mature implementation.
- **A training corpus.** Open-source Dart code, filtered to the Bumi subset, supplies real programs, and Dart's `///` documentation comments supply natural-language descriptions paired with them.

### 3.2 The Compiler Pipeline

```
.bumi --lex (flex)--> tokens --parse (bison)--> AST --resolve--> AST + symbols --fold/lower--> bytecode (.bbc)
                                                 |                    |                              |
                                                 +------ MEIR-S JSON (AST + meta + symbols + lost map) <-+
```

1. **Lex and parse** build an AST in which each node has a source span (`line:col-line:col`).
2. **Resolve** builds scopes, binds every identifier to a symbol, and checks basic types.
3. **Constant folding** evaluates `const` declarations and literal sub-expressions.
4. **Lowering** gives each local variable a VM slot and each function a numeric ID, then emits bytecode.
5. **Emit** writes the bytecode file and the MEIR-S file.

Steps 3 and 4 discard information. Rather than lose it, the compiler records it in MEIR-S (Section 3.3). The target VM (Appendix B) uses a small stack instruction set: `PUSH_INT`, `LOAD`/`STORE` by slot, arithmetic, `CALL`/`RET` by function ID, conditional and unconditional jumps, and `HALT`.

**[TODO]** Describe the current state of the implementation: which passes run today, and which changes Bumi v0.0.1 needed (comparison opcodes, a `PRINT` opcode, call frames, and the opcode-numbering gap between `0x09` and `0x10`).

### 3.3 MEIR-S: the Storage Layer

MEIR-S stores one compilation unit as JSON. The node table forms a flat array whose index equals each node's preorder position, and children refer to nodes by that index. A flat table makes nodes easy to annotate, edit and compare. Each node carries its kind, its attributes (name, operator, type or value), its children, its span and an open `meta` object.

Next to the nodes, MEIR-S keeps the **lost-identifier map**, a set of tables that record what lowering erases:

| Table | Maps | Erased by |
|-------|------|-----------|
| `symbols` | symbol → name, VM slot, scope, declaring node | locals and parameters becoming `LOAD`/`STORE <slot>` |
| `functions` | function → name, function ID | calls becoming `CALL <id>` |
| `constants` | constant → name, value, defining expression, nodes it was folded into | constant folding into `PUSH_INT` |
| `anon` | placeholder → symbol, function or constant | anonymization (Section 3.4) |
| `pc_map` | bytecode offset → node | code generation |

The map serves three purposes. A disassembler can print bytecode with real names. A `restore` step can turn anonymized model output back into readable source. And for training, the map becomes the answer key for the name-recovery task, in the same way DIRE [11] uses original names as labels.

**Metadata.** Each node's `meta` object holds a `prompt` (natural-language intent), the prompt's source, free-form `tags`, and an `origin` (`source`, `model` or `edited`) that tracks which nodes a model wrote. Prompts come from three places:

- A `/// text` documentation comment attaches to the following function or constant.
- A `// @prompt: text` line comment attaches to the following statement.
- An external tool can merge in prompts by node or by symbol path, such as `factorial/loop#0`.

MEIR-S serves as the source of truth. It runs to about 23 times the token count of the source (Section 4), so a model never sees it.

### 3.4 MEIR-T: the Token Layer

MEIR-T turns the same tree into the shortest stream of tokens that still determines it. It relies on four decisions.

**1. Fixed-arity prefix notation.** The tree appears in preorder: each node's *head token* comes first, followed by its attribute tokens and then its children. Each head token fixes how many children follow. Where a node kind has a variable number of children (a block, a call, a function, a compilation unit), the count forms part of the head token itself: `^Blk3` names a block with three statements. Because counts are fixed, the stream needs no parentheses, braces or semicolons. Logicians know this idea as Polish notation.

**2. Anonymized names.** Functions become `$f0, $f1, …`, top-level constants become `$c0, $c1, …`, and parameters and locals become `$v0, $v1, …`, with variable numbering restarting in each function. Each placeholder costs exactly one token, so the cost no longer depends on name length. `main`, built-ins, literals, type names and prompt text stay unchanged. For tasks where names carry meaning, a `--names=real` option keeps the real identifiers.

**3. Implicit node IDs.** A node's ID equals its preorder position, which anyone reading the stream can count. MEIR-T therefore never writes IDs. They appear only inside edit operations.

**4. Prompts only where they earn their cost.** A prompt appears as `^P text ^/P` just before the node it describes. By default only prompts on functions and constants go into MEIR-T (Section 4.4 explains why).

**Example.** The Dart function

```dart
/// Computes n factorial iteratively.
int factorial(int n) {
  var result = 1;
  for (var k = 2; k <= n; k = k + 1) { result = result * k; }
  return result;
}
```

becomes the MEIR-T stream

```
^P Computes n factorial iteratively. ^/P ^Fn2 $f1 :int ^Param $v0 :int ^Blk3 ^Var $v1 1 ^For ^Var $v2 2 ^Bin<= $v2 $v0 ^Asg $v2 ^Bin+ $v2 1 ^Blk1 ^Asg $v1 ^Bin* $v1 $v2 ^Ret $v1
```

Read left to right: a function `$f1` returning `int` with two children (one parameter and one body block); the parameter `$v0` of type `int`; a block of three statements; a variable `$v1` initialized to `1`; a `for` loop whose four children form the initializer, condition, update and body; and finally a return of `$v1`.

**Vocabulary.** About 200 MEIR-T symbols get added to the tokenizer as whole tokens: every head token in the node table (Appendix A), the placeholders `$v0`–`$v63`, `$f0`–`$f15` and `$c0`–`$c15`, the type tokens, the prompt markers and the edit operations. Each added token absorbs the space before it. Section 4 shows that MEIR-T only saves tokens with this step.

**Edit operations.** For editing tasks the model emits operations on preorder IDs of the input tree instead of new code:

| Operation | Form | Effect |
|-----------|------|--------|
| Replace | `^Replace <id> <node>` | Replace the subtree at `id` |
| Insert | `^Insert <parent> <index> <node>` | Insert a child into a block, call or unit |
| Delete | `^Delete <id>` | Remove a child from a block, call or unit |
| SetPrompt | `^SetPrompt <id> ^P text ^/P` | Set a node's prompt |
| Name | `^Name <placeholder> <identifier>` | Propose a real name (name recovery) |

To change the factorial loop so that it starts at 1, the model writes `^Replace 30 1`: node 30 holds the literal `2` in the whole sample program (the program used in Section 4). The compiler first resolves all IDs in one batch to stable internal IDs, then applies the operations together, so their order within a batch does not change the result.

### 3.5 Properties of MEIR-T

The prefix encoding works only if a stream decodes to exactly one tree. This subsection proves that and derives a validity check from the proof.

**Definitions.** Let every MEIR-T token *t* have a *child count* α(*t*) ≥ 0, given by the node table (Appendix A). Leaves (names, integers, `true`, `false`, `^Nil`) have α = 0. For the moment, set attribute tokens and prompts aside: each head token has a fixed list of attribute slots, so they can be read deterministically and do not affect the argument. A sequence of node tokens *t*₁ … *t*ₙ **encodes a tree** if it equals the preorder listing of some tree in which each node *t*ᵢ has exactly α(*t*ᵢ) children.

**Proposition 1 (unique decoding).** If a sequence encodes a tree, it encodes exactly one tree.

*Proof (induction on sequence length n).* For n = 1 the sequence holds a single token, which must be a leaf; the tree consists of that leaf alone. For n > 1, preorder places the root first, so the root must be *t*₁, and it has *k* = α(*t*₁) children. The remaining sequence *t*₂ … *t*ₙ lists the preorder encodings of those *k* subtrees one after another. The first subtree's encoding must be the *shortest* prefix of *t*₂ … *t*ₙ that encodes a tree, because by the counting argument below, no proper prefix of a tree's encoding is itself complete. So the boundary of the first subtree is determined, and by the same argument so is each subsequent boundary. Each subtree's encoding has length less than n, so by the induction hypothesis each decodes uniquely. Hence the whole tree is unique. ∎

The counting argument uses a single integer, the number of *open slots* still waiting for a node:

- Start with *need* = 1 (the root).
- For each token *t*: *need* ← *need* − 1 + α(*t*).

**Lemma.** A sequence encodes a tree exactly when *need* stays ≥ 1 before every token and equals 0 after the last one.

*Sketch.* Each token fills one open slot and opens α(*t*) new ones. *need* reaching 0 means every opened slot has been filled. If it reached 0 before the end, the tree would already be complete and the remaining tokens would have no slot to fill. Hence a complete encoding never has a proper prefix that is also complete, which the proof of Proposition 1 relies on. ∎

**Algorithm 1 (validity check and decoding mask).** The lemma turns directly into a checker that runs in time linear in the stream's length. MEIR-T needs more than a counter, because children have *categories* (a `^For` expects an initializer, a condition, an update and a block). The checker therefore keeps a stack of expected slot categories:

```
stack ← [Unit]                                  # the slot for the root
for each token t:
    slot ← pop(stack)
    if t does not fit slot:  reject             # e.g. a statement where an expression must go
    push t's attribute slots and child slots onto the stack, in reverse order
accept if the stack is empty after the last token; otherwise reject
```

Used during generation, the same stack gives the **decoding mask**: the legal next tokens are exactly those that fit the slot on top of the stack. Constrained decoding in the style of PICARD [15] then needs no incremental parser; it needs one stack pop and one lookup per token. A scope check like Synchromesh's [13] can be added by also tracking which placeholders have been declared, which limits names to variables already in scope.

**Proposition 2 (implicit IDs).** Because the decoded tree is unique, so is its preorder numbering. Every reader, whether the model, the compiler or an evaluation script, therefore assigns the same ID to the same node without IDs ever appearing in the stream. ∎

**[TODO]** Add the round-trip property, source → MEIR → pretty-printed source → MEIR′ yields the same tree, and say how the test suite checks it.

---

## 4. Token-Efficiency Analysis

This section measures how many tokens MEIR-T saves and finds the conditions under which those savings disappear.

### 4.1 Method

- **Tokenizer:** the Qwen2.5-Coder-0.5B tokenizer [9], the likely base model for Phase 2.
- **Sample program:** three functions (`sumTo`, `factorial`, `maxOf`), one constant and `main`; **72 AST nodes, 18 statements and 10 call or binary expressions**. Each function carries a one-line `///` description.
- **Name variants:** a *short* version (`n`, `total`, `i`) and a *long* version (`upperBound`, `accumulatedTotal`, `currentIndex`), to test sensitivity to naming style.
- **Encodings compared:** Dart source with and without documentation comments; MEIR-S JSON; S-expressions with long and short kind names, with and without explicit IDs; and MEIR-T with anonymized and real names, with prompts at increasing density.
- **Vocabulary:** each encoding counted twice, with the base vocabulary and with the ~200 MEIR-T tokens added.
- **Tooling:** a Python script (`tools/meir_tokens.py`) builds the sample tree, prints it in every encoding and counts tokens with the Hugging Face `tokenizers` library.

**Threat to validity.** One hand-built sample cannot represent real code. These numbers show the *shape* of the trade-offs; Section 5 plans to repeat the measurement on the full corpus.

### 4.2 Results

**Table 1.** Token counts for the 72-node sample.

| Encoding | Base vocabulary | Extended vocabulary | Change vs. source (short / long names) |
|----------|----------------:|--------------------:|------------------------|
| Dart source, no comments (short / long) | 165 / 212 | — | baseline |
| Dart source + `///` comments (short / long) | 193 / 240 | — | baseline with prompts |
| MEIR-S JSON | 3,798 | — | about 23× larger (never sent to a model) |
| S-expression, long kind names | 334 | 317 | +92% / +50% |
| S-expression, short kinds, anonymized | 287 | 143 | −13% / −33% |
| S-expression with explicit `#id` on each node | 459 | 370 | +124% / +75% |
| **MEIR-T, anonymized** | 279 | **112** | **−32% / −47%** |
| MEIR-T, real names (short / long) | 203 / 250 | 116 / 163 | −30% / −23% |
| **MEIR-T, anonymized + function prompts** | 319 | **143** | **−26% / −40%** vs. source + comments |
| MEIR-T + function and 18 statement prompts | 535 | 305 | +58% / +27% vs. source + comments |
| MEIR-T + function, statement and 10 expression prompts | 615 | 355 | +84% / +48% vs. source + comments |
| Lost-identifier map, if sent to the model | 80 | — | must stay out of the context |

**Table 2.** Output tokens for one edit: changing the factorial loop to start at 1.

| Edit form | Tokens | Relative to regeneration |
|-----------|-------:|---------|
| Regenerate the whole function as source | 55 | 1× |
| Search-and-replace pair | 18 | about 3× smaller |
| MEIR-T `^Replace 30 1` (extended vocabulary) | 6 | about 9× smaller |

### 4.3 What the Results Show

**Prefix notation beats S-expressions.** With the extended vocabulary, MEIR-T needs 112 tokens against 143 for the best S-expression, since the parentheses in an S-expression cost tokens and carry no information once arity becomes fixed.

**The added vocabulary decides everything.** With the base vocabulary MEIR-T costs 279 tokens, **69% more** than the 165-token source. BPE breaks unfamiliar symbols such as `^Blk3` and `$v12` into several pieces, so a notation that looks shorter on paper turns out longer for the model. Only with the ~200 added tokens does MEIR-T come out ahead.

**Explicit node IDs cancel the savings.** Writing an ID on every node adds 75–124%. Implicit preorder IDs (Proposition 2) avoid this cost entirely.

**Anonymization matters most for long names.** Switching from real to anonymized names saves little with short names (116 → 112 tokens) but a lot with long names (163 → 112). The savings range of 32–47% reflects mostly the naming style of the code.

**Edits gain the most.** An edit operation needs about a ninth of the tokens of regenerating the function, and a third of a search-and-replace pair. Unlike the input savings, this gain does not depend much on naming style.

### 4.4 The Break-Even Point for Metadata

Metadata that the source would include anyway, such as documentation comments, costs about the same in either form: function prompts add 31 tokens as `^P … ^/P` and 28 tokens as `///` comments. Metadata that exists *only* in MEIR, such as prompts on statements and expressions, adds cost with nothing to offset it. The question becomes: how much of it can MEIR-T afford?

Let the *savings budget* be the difference between source with comments and MEIR-T with function prompts:

- Short names: *S* = 193 − 143 = **50 tokens**, or about 0.7 tokens per node.
- Long names: *S* = 240 − 143 = **97 tokens**, or about 1.35 tokens per node.

Adding prompts to all 18 statements raised MEIR-T from 143 to 305 tokens, so each statement prompt costs about *p* = 162 / 18 = **9 tokens**. The largest number of statement prompts MEIR-T can carry before it costs more than source equals

  *k*\* = *S* / *p*

- Short names: *k*\* = 50 / 9 ≈ 5.6 prompts, or **one prompt per ~3.2 statements**.
- Long names: *k*\* = 97 / 9 ≈ 10.8 prompts, or **one prompt per ~1.7 statements**.

Past that density, MEIR-T input costs more than plain source. Prompts on expressions cost about the same as statement prompts but cover even less code, so the design discourages them.

### 4.5 Conditions Under Which MEIR Stops Paying Off

| # | Condition | Effect | Mitigation |
|---|-----------|--------|------------|
| C1 | Dense prompts (more than one per 2–3 statements, or any on expressions) | Input 27–84% larger than source | Prompts on functions and constants only; summarize statement intent in the function prompt |
| C2 | No added vocabulary | +69% vs. source | Add the ~200 tokens and train their embeddings |
| C3 | Explicit node IDs | +75–124% | Implicit preorder IDs |
| C4 | Tasks that need real names | Savings drop to 23–30% | `--names=real`; still smaller than source |
| C5 | Sending MEIR-S or the lost map to the model | +80 tokens for the map; JSON 23× | Keep both outside the context; only `restore` reads them |
| C6 | Edits that touch most of a function | Many small operations add up | Replace the whole function in one operation once more than about half its nodes change (an estimate, not yet measured) |
| C7 | Pretrained models have seen lots of Dart and no MEIR-T | Fewer tokens can still lose if accuracy drops and retries add up | Measure total tokens per *correct* solution (Section 5) |
| C8 | Very small inputs | Savings of a few tokens do not justify the pipeline | Use MEIR for whole functions or units |

**Summary.** MEIR-T pays off most reliably for **edits** (3–9× smaller output) and for **whole functions or units with prompts on declarations only** (about 25–47% smaller input). It does not pay off without the added vocabulary, with explicit IDs, or with dense fine-grained prompts.

---

## 5. Planned Evaluation

Section 4 measured cost. Whether MEIR-T helps in practice depends on whether a model can work with it accurately, which this section plans to test.

### 5.1 Tasks

| Task | Input → Output | Automatic check |
|------|----------------|-----------------|
| T1 Understand | MEIR-T → prompt or summary | Text-overlap scores and spot checks |
| T2 Generate | prompt → MEIR-T | Parses, resolves, runs on the VM, passes unit tests |
| T3 Name recovery | anonymized MEIR-T → `^Name` operations | Exact match and F1 against the lost-identifier map |
| T4 Edit | MEIR-T + instruction → edit operations | Edited program runs and passes tests |
| T5 Complete | MEIR-T with a hole → subtree | Runs and passes tests |

Every task except T1 gets checked automatically: decode the model's output to MEIR, pretty-print it as Bumi, compile it, run it on the VM and run its tests. The Dart oracle checks the compiler itself.

### 5.2 Data

- **Real code:** Dart files from permissively licensed open-source packages, filtered to the Bumi subset. `///` comments supply prompts automatically. Following The Stack [10], the pipeline removes near-duplicates and splits training and test data *by repository*, not by file, so near-copies of a test function cannot leak into training.
- **Synthetic code:** a generator that writes random valid Bumi programs with templated prompts. Since every program runs, every label gets checked.
- **Edits:** recorded mutations (rename, change a loop bound, insert and fix a bug), and before-and-after pairs turned into edit operations with GumTree [7].
- **Hole filling:** whole subtrees masked by preorder ID, following AST-T5's subtree masking [8].

### 5.3 Models

- **Main:** Qwen2.5-Coder-0.5B [9] fine-tuned with QLoRA [21] on a 6 GB GPU, with the new token embeddings trained.
- **Baseline 1:** the same model given *Dart source* in and out, to separate the effect of the encoding from the effect of fine-tuning.
- **Baseline 2:** a tiny decoder-only transformer (10–30M parameters) trained from scratch on MEIR-T, to show whether pretraining on source code helps with MEIR-T.
- **Optional baseline:** a large model used without training, through grammar prompting [17] or Training-Free GRPO [22], to measure what in-context methods achieve and what they cost in prompt tokens.

### 5.4 Metrics

Parse rate, resolve rate, pass@k [5], name-recovery accuracy, and, most importantly for this paper's question, **total tokens per correct solution**, counting prompts, outputs and retries. That metric directly tests condition C7.

**[TODO]** Report the preliminary fine-tuning attempts from November 26–30: setup, model, data size and what went wrong. Even failed runs count as results if described clearly.

---

## 6. Discussion and Limitations

**The accuracy question remains open.** Every gain in Section 4 assumes the model works as well with MEIR-T as with source. Pretrained code models have seen billions of tokens of ordinary source and none of MEIR-T, and their new token embeddings start untrained. A model that needs two attempts on MEIR-T where it needed one on source loses the savings. The planned *tokens per correct solution* metric addresses this directly.

**Training versus prompting.** In-context methods avoid training but cannot add vocabulary tokens, so under them MEIR-T costs more than source (condition C2). They also have to describe the notation in every prompt. Fine-tuning remains the only way to get both the added vocabulary and a model that knows the notation. In-context methods still make a useful comparison point.

**Scope of the language.** Bumi v0.1 has no strings, lists, classes or closures. Real programs use all of these, and each will add node kinds and vocabulary. The current savings may shrink or grow as the language grows.

**Sample size.** All measurements come from one 72-node program. Real code has different proportions of names, literals and comments.

**Edit addressing.** Preorder IDs change after every edit, and multi-digit IDs cost more than one token. A model also has to count nodes correctly to address them, which may prove hard without training.

**[TODO]** Add any limitations raised in peer review.

---

## 7. Conclusion and Future Work

This paper presented MEIR, a two-layer intermediate representation that keeps a program's full syntax tree, its natural-language intent, and the information compilation discards, while giving a language model a much shorter view of the same program. The token layer, MEIR-T, decodes uniquely, supports a linear-time validity check that doubles as a constrained-decoding mask, and avoids writing node IDs. On a sample program it cut input tokens by 32–47% and edit output by about 9×. The analysis also found clear limits: the savings depend entirely on adding the notation to the tokenizer's vocabulary, and they disappear with explicit IDs or dense statement-level prompts.

These results matter because the cost of LLM-assisted programming scales with tokens, and most of that cost comes from editing existing code, where MEIR shows its largest gain. They also show that a "compact" encoding needs measuring with the actual tokenizer, since a notation that looks shorter can cost more.

**Future work:**

1. Finish the compiler milestones: resolver, lowering, VM, round-trip tests and the anonymize/restore tools.
2. Build the corpus pipeline and repeat the token measurements on real code.
3. Run the fine-tuning experiments in Section 5 and report tokens per correct solution against the source baseline.
4. Extend Bumi with strings, lists and classes, and study how the vocabulary grows.
5. Compare against in-context approaches such as grammar prompting [17] and Training-Free GRPO [22].
6. Explore whether MEIR generalizes beyond Bumi to full Dart or to other languages.

---

## References

[1] Alfred V. Aho, Monica S. Lam, Ravi Sethi, and Jeffrey D. Ullman. *Compilers: Principles, Techniques, and Tools.* Pearson/Addison-Wesley, Boston, MA, 2nd edition, 2006.

[2] Uri Alon, Shaked Brody, Omer Levy, and Eran Yahav. code2seq: Generating sequences from structured representations of code. In *Proceedings of the International Conference on Learning Representations (ICLR)*, 2019. arXiv:1808.01400.

[3] Uri Alon, Meital Zilberstein, Omer Levy, and Eran Yahav. code2vec: Learning distributed representations of code. *Proceedings of the ACM on Programming Languages*, 3(POPL):40:1–40:29, 2019.

[4] Tom B. Brown, Benjamin Mann, Nick Ryder, Melanie Subbiah, Jared Kaplan, Prafulla Dhariwal, et al. Language models are few-shot learners. In *Advances in Neural Information Processing Systems 33 (NeurIPS)*, pages 1877–1901, 2020.

[5] Mark Chen, Jerry Tworek, Heewoo Jun, Qiming Yuan, Henrique Ponde de Oliveira Pinto, Jared Kaplan, et al. Evaluating large language models trained on code. arXiv preprint arXiv:2107.03374, 2021.

[6] Qibin Chen, Jeremy Lacomis, Edward J. Schwartz, Claire Le Goues, Graham Neubig, and Bogdan Vasilescu. Augmenting decompiler output with learned variable names and types. In *Proceedings of the 31st USENIX Security Symposium*, Boston, MA, USA, 2022.

[7] Jean-Rémy Falleri, Floréal Morandat, Xavier Blanc, Matias Martinez, and Martin Monperrus. Fine-grained and accurate source code differencing. In *Proceedings of the 29th ACM/IEEE International Conference on Automated Software Engineering (ASE)*, pages 313–324, Västerås, Sweden, 2014.

[8] Linyuan Gong, Mostafa Elhoushi, and Alvin Cheung. AST-T5: Structure-aware pretraining for code generation and understanding. In *Proceedings of the 41st International Conference on Machine Learning (ICML)*, PMLR 235, pages 15839–15853, 2024.

[9] Binyuan Hui, Jian Yang, Zeyu Cui, Jiaxi Yang, Dayiheng Liu, Lei Zhang, et al. Qwen2.5-Coder technical report. arXiv preprint arXiv:2409.12186, 2024.

[10] Denis Kocetkov, Raymond Li, Loubna Ben Allal, Jia Li, Chenghao Mou, Carlos Muñoz Ferrandis, et al. The Stack: 3 TB of permissively licensed source code. *Transactions on Machine Learning Research*, 2023. arXiv:2211.15533.

[11] Jeremy Lacomis, Pengcheng Yin, Edward J. Schwartz, Miltiadis Allamanis, Claire Le Goues, Graham Neubig, and Bogdan Vasilescu. DIRE: A neural approach to decompiled identifier naming. In *Proceedings of the 34th IEEE/ACM International Conference on Automated Software Engineering (ASE)*, pages 628–639, San Diego, CA, USA, 2019.

[12] Changan Niu, Chuanyi Li, Vincent Ng, Jidong Ge, Liguo Huang, and Bin Luo. SPT-Code: Sequence-to-sequence pre-training for learning source code representations. In *Proceedings of the 44th International Conference on Software Engineering (ICSE)*, Pittsburgh, PA, USA, 2022.

[13] Gabriel Poesia, Oleksandr Polozov, Vu Le, Ashish Tiwari, Gustavo Soares, Christopher Meek, and Sumit Gulwani. Synchromesh: Reliable code generation from pre-trained language models. In *Proceedings of the International Conference on Learning Representations (ICLR)*, 2022. arXiv:2201.11227.

[14] Veselin Raychev, Martin Vechev, and Andreas Krause. Predicting program properties from "Big Code". In *Proceedings of the 42nd ACM SIGPLAN-SIGACT Symposium on Principles of Programming Languages (POPL)*, pages 111–124, Mumbai, India, 2015.

[15] Torsten Scholak, Nathan Schucher, and Dzmitry Bahdanau. PICARD: Parsing incrementally for constrained auto-regressive decoding from language models. In *Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing (EMNLP)*, pages 9895–9901, 2021.

[16] Rico Sennrich, Barry Haddow, and Alexandra Birch. Neural machine translation of rare words with subword units. In *Proceedings of the 54th Annual Meeting of the Association for Computational Linguistics (ACL)*, pages 1715–1725, Berlin, Germany, 2016.

[17] Bailin Wang, Zi Wang, Xuezhi Wang, Yuan Cao, Rif A. Saurous, and Yoon Kim. Grammar prompting for domain-specific language generation with large language models. In *Advances in Neural Information Processing Systems 36 (NeurIPS)*, 2023. arXiv:2305.19234.

[18] Pengcheng Yin and Graham Neubig. A syntactic neural model for general-purpose code generation. In *Proceedings of the 55th Annual Meeting of the Association for Computational Linguistics (ACL)*, pages 440–450, Vancouver, Canada, 2017.

**New since Assignment B. Check each against the original source before the final draft:**

[19] Stephen C. Johnson. Yacc: Yet another compiler-compiler. Computing Science Technical Report 32, Bell Laboratories, Murray Hill, NJ, 1975. Reprinted in the *UNIX Programmer's Manual*, Seventh Edition.

[20] Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, and Weizhu Chen. LoRA: Low-rank adaptation of large language models. In *Proceedings of the International Conference on Learning Representations (ICLR)*, 2022. arXiv:2106.09685.

[21] Tim Dettmers, Artidoro Pagnoni, Ari Holtzman, and Luke Zettlemoyer. QLoRA: Efficient finetuning of quantized LLMs. In *Advances in Neural Information Processing Systems 36 (NeurIPS)*, 2023. arXiv:2305.14314.

[22] Y. Cai et al. Training-free group relative policy optimization. arXiv preprint arXiv:2510.08191, 2025. **[TODO: confirm full author list.]**

[23] Zhihong Shao, Peiyi Wang, Qihao Zhu, Runxin Xu, Junxiao Song, et al. DeepSeekMath: Pushing the limits of mathematical reasoning in open language models. arXiv preprint arXiv:2402.03300, 2024. (Introduces GRPO.)

---

## Appendix A: MEIR Node Kinds and MEIR-T Head Tokens

| Kind | Attributes | Children (in order) | MEIR-T head |
|------|-----------|---------------------|-------------|
| `Unit` | — | *n* top-level declarations | `^Unit<n>` |
| `Fn` | name, return type | *k* `Param`, then 1 `Blk` (*n* = *k* + 1) | `^Fn<n> name :type` |
| `Param` | name, type | — | `^Param name :type` |
| `Const` | name, type | 1 expression | `^Const name :type` |
| `Blk` | — | *n* statements | `^Blk<n>` |
| `Var` | name, optional type, final flag | 1 initializer | `^Var name` / `^Final name` |
| `Asg` | name, operator (`=`, `+=`, `-=`, `*=`) | 1 expression | `^Asg name`, `^Asg+ name`, … |
| `ExprStmt` | — | 1 expression | `^Expr` |
| `If` | — | condition, then-block | `^If` |
| `IfElse` | — | condition, then-block, else-block or `If`/`IfElse` | `^IfElse` |
| `While` | — | condition, block | `^While` |
| `For` | — | initializer or `Nil`, condition or `Nil`, update or `Nil`, block | `^For` |
| `Ret` | — | 1 expression | `^Ret` |
| `Ret0` | — | — | `^Ret0` |
| `Bin` | operator (`+ - * / ~/ % == != < <= > >= && \|\|`) | left, right | `^Bin<op>`, e.g. `^Bin<=` |
| `Un` | operator (`!`, `-`) | 1 expression | `^Un!`, `^Un-` |
| `Call` | name | *n* arguments | `^Call<n> name` |
| `Id` | name | — | bare name |
| `Int` | value | — | bare decimal literal |
| `Bool` | value | — | `true` / `false` |
| `Nil` | — | — (empty `for` slot) | `^Nil` |

In v0.1 the count *n* ranges from 0 to 15, and each count forms part of a single token (`^Blk3`).

**MEIR-T grammar (EBNF):**

```ebnf
stream      = node ;
node        = [ prompt ] ( leaf | head { attr } { node } ) ;  (* number of child nodes fixed by head *)
prompt      = "^P" text "^/P" ;
leaf        = NAME | INT | "true" | "false" | "^Nil" ;
attr        = NAME | TYPE ;
TYPE        = ":int" | ":bool" | ":void" ;
NAME        = PLACEHOLDER | IDENT ;
PLACEHOLDER = "$v" digit+ | "$f" digit+ | "$c" digit+ ;
```

## Appendix B: Bumi VM Instruction Set (v0.0.1)

| Opcode | Instruction | Operand |
|--------|-------------|---------|
| `0x01` | `PUSH_INT` | value |
| `0x02` | `LOAD` | slot |
| `0x03` | `STORE` | slot |
| `0x04` | `ADD` | — |
| `0x05` | `SUB` | — |
| `0x06` | `MUL` | — |
| `0x07` | `DIV` | — |
| `0x08` | `CALL` | function ID |
| `0x09` | `RET` | — |
| `0x10` | `JMP` | offset |
| `0x11` | `JMP_IF_FALSE` | offset |
| `0x12` | `HALT` | — |

**[TODO]** Add the opcodes planned for v0.1 (comparisons, `NOT`, `PRINT`) and decide whether the jump from `0x09` to `0x10` was intended.
