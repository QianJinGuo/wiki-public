---

title: "Agentic RL: Token-In, Token-Out Done Right"
created: 2026-06-02
updated: 2026-12-04
type: entity
tags: [rl, agent, reinforcement-learning]
source: [[raw/articles/agentic-rl-token-in-token-out]]
confidence: 0.75
review_value: 6
sources:
  - raw/articles/agentic-rl-token-in-token-out
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Agentic RL: Token-In, Token-Out Done Right

## 摘要

Training an LLM agent with RL looks identical to single-turn RL until tools enter the loop — then loss spikes and shape-mismatch crashes appear for no obvious reason. The root cause is that the rollout loop silently re-tokenizes the conversation between turns, and because decoding is not injective, the re-encoded token sequence can differ from the tokens the model actually sampled, putting the gradient on a trajectory the policy never produced ^[raw/articles/agentic-rl-token-in-token-out.md:19-29]. The fix is one rule — never re-encode tokens you've decoded — implemented as a token buffer plus a "tool-response delta" trick, gated by a single narrow property (prefix preservation for tool messages) that 18 of 19 major open-weight chat templates already satisfy ^[raw/articles/agentic-rl-token-in-token-out.md:29-29] ^[raw/articles/agentic-rl-token-in-token-out.md:318-340].

## 核心要点

- In RL you optimize on the exact tokens the model sampled — not tool responses, not re-rendered text. This reads like a definition until a tool call breaks it ^[raw/articles/agentic-rl-token-in-token-out.md:59-95].
- Tokenization is not reversible: decode a sequence, re-encode the text, and BPE merging plus JSON serialization freedom (whitespace, argument order, `false` vs `False`) can land you on a different token sequence ^[raw/articles/agentic-rl-token-in-token-out.md:134-138].
- The "natural" MITO loop (keep a message list, re-render each turn, tokenize the whole conversation at the end) loses per-turn boundaries and silently backprops on retokenized ids — broken math, no crash ^[raw/articles/agentic-rl-token-in-token-out.md:144-190].
- TITO keeps sampled tokens in one append-only buffer; the parsed tool call is used for routing only and never feeds back into the prompt; encoding is never applied to anything decoded ^[raw/articles/agentic-rl-token-in-token-out.md:198-244].
- The one remaining template operation — wrapping a tool result — is solved by diffing two dummy renders and appending the suffix by id ^[raw/articles/agentic-rl-token-in-token-out.md:250-279].
- This trick requires the chat template to be prefix-preserving for tool messages only; a 12-line property test checks it, and Qwen3 is the lone mainstream violator, fixable with a one-line Jinja change ^[raw/articles/agentic-rl-token-in-token-out.md:281-295,340-414].
- History rewriting (context compaction, `clear_thinking`, sub-agent summaries) genuinely breaks TITO — the workaround is freezing everything before the last rewrite as prompt and training only on the loss-bearing tail ^[raw/articles/agentic-rl-token-in-token-out.md:472-488].
- Per-model renderer libraries (e.g. PrimeIntellect's `renderers`, `tinker-cookbook`) buy a unified API and loud failures, but for RL most of that guards against re-encoding bugs TITO never has ^[raw/articles/agentic-rl-token-in-token-out.md:416-466].

## 深度分析

### Where tools break the token boundary

The single-turn RL loop is clean: sample a prompt, tokenize it, generate, score, backprop on the assistant tokens ^[raw/articles/agentic-rl-token-in-token-out.md:35-59]. Multi-turn with tools seems like a pure extension — emit a tool call, run the tool, append the result, continue — and the naive rule "backprop on the tokens the model produced" carries over, since tool responses did not come from the policy ^[raw/articles/agentic-rl-token-in-token-out.md:61-93]. The failure is not conceptual but mechanical: at every tool boundary the pipeline runs *backwards*. The model emits token ids; you don't know whether it called a tool until you decode the ids into text and parse the structure; the parsed message is then appended and everything gets re-encoded for the next turn ^[raw/articles/agentic-rl-token-in-token-out.md:116-134].

That round-trip is where the invariant dies. Decoding is not injective — many distinct token sequences decode to the same string — so decode-then-encode can return a different sequence than the one sampled ^[raw/articles/agentic-rl-token-in-token-out.md:134-138]. The instability is compounded by everything stacked on top of BPE: JSON serialization with negotiable whitespace, argument ordering, boolean casing, and how special tokens get re-rendered after a parse ^[raw/articles/agentic-rl-token-in-token-out.md:138-138]. The code never crashes on this; it just puts the gradient on a sequence the model never sampled, making the RL signal silently unreliable — which is exactly why the bug survives testing and shows up later as weird loss spikes and shape mismatches ^[raw/articles/agentic-rl-token-in-token-out.md:21-29].

### Decoding-does-not-undo-encoding and the MITO trap

The loop everyone writes first (the article calls it MITO) keeps the conversation as a message list, renders and generates per turn, then tokenizes the *entire* conversation at the end for the loss computation ^[raw/articles/agentic-rl-token-in-token-out.md:144-172]. It fails twice. First, tokenizing the full conversation destroys the per-turn boundaries, so the trainer must recover which token indices belong to assistant turns by walking role markers — a per-template parser burden that motivated the `renderers` library's `message_indices` array ^[raw/articles/agentic-rl-token-in-token-out.md:186-188]. Second, and much worse, the final re-tokenization can produce different ids than the sampled ones, so the gradient targets tokens the policy never produced — the rule from the first section breaks exactly where you didn't expect ^[raw/articles/agentic-rl-token-in-token-out.md:190-190].

The TITO fix inverts the data structure: the sampled tokens accumulate in a single running buffer that is the source of truth, while the message list is demoted to bookkeeping. Parsing still happens — tool dispatch requires it — but the parsed dict is used for routing only and never re-enters the prompt ^[raw/articles/agentic-rl-token-in-token-out.md:198-200]. Both MITO failures vanish structurally: the loss mask is built as each chunk is appended (boundaries are known at append time, never reconstructed), and the buffer is never re-encoded, so the non-injective round-trip is simply never exercised — even a non-canonical sample like `[he][llo]` stays verbatim under the gradient ^[raw/articles/agentic-rl-token-in-token-out.md:240-244,466-466]. The only template-aware operation left in the loop is "tokenize the tool response and append"; everything else is token concatenation ^[raw/articles/agentic-rl-token-in-token-out.md:246-246].

### Prefix preservation and the tool-response delta

The one remaining template operation still needs a solution: turning a tool result like `"4"` into the fully wrapped sequence the model expects (`<|im_start|>user\n<tool_response>...`). The trick is to render the conversation twice — with and without the tool message — subtract, and append the suffix delta by id ^[raw/articles/agentic-rl-token-in-token-out.md:250-275]. The prefix doesn't even need to be a real conversation; any dummy ending in an assistant tool call works, because the delta depends only on the tool message and the template's transition logic ^[raw/articles/agentic-rl-token-in-token-out.md:279-279].

This has exactly one precondition: **prefix preservation for tool messages** — rendering a conversation with an appended tool result must extend the render without it, token for token ^[raw/articles/agentic-rl-token-in-token-out.md:281-295]. What makes this tractable is how narrow the property is: it constrains only tool messages; the template may collapse old thinking, rewrite the system prompt, or reorder fields anywhere else ^[raw/articles/agentic-rl-token-in-token-out.md:295-295]. It's checkable with a 12-line property test that runs in milliseconds against any newly shipped model ^[raw/articles/agentic-rl-token-in-token-out.md:297-316]. Empirically, 18 of 19 major open-weight families (Qwen2.5/2.5-Coder/3-VL/3.5/3.6, DeepSeek-V3.1/R1, Llama 3.1/3.2/4, Gemma 4, gpt-oss, GLM-4.5/5, MiniMax-M2.1) already pass untouched — the property is the quiet default, not a demanding condition ^[raw/articles/agentic-rl-token-in-token-out.md:318-340].

The lone violator, Qwen3, slips an empty `<think>...</think>` block in front of the tool call only when its turn is the last one; appending a tool result demotes that turn and drops the block, breaking the prefix at exactly that spot — gated by a single Jinja conditional on `loop.last` and `reasoning_content` ^[raw/articles/agentic-rl-token-in-token-out.md:399-405]. The fix is one line (`{%- if true %}`), costs nothing at inference, and restores prefix preservation for training ^[raw/articles/agentic-rl-token-in-token-out.md:407-414].

### Reward/advantage implications and honest edges

Because TITO guarantees the gradient lands on exactly the sampled tokens, everything above the token level — reward computation, advantage estimation, PPO/GRPO importance ratios — inherits well-defined semantics over tool-augmented rollouts: assistant spans carry loss, tool spans are masked out as environment tokens ^[raw/articles/agentic-rl-token-in-token-out.md:89-108,224-226]. The genuine exception is history rewriting. Agents that edit their own past — Z.ai's `clear_thinking`, Claude Code/aider/Codex-style context compaction, sub-agent trace summarization — make the "previous turn" the next step conditions on a sequence that never existed as a sampled trajectory; the PPO/GRPO ratio has nothing to say about such a Frankenstein prompt, and the objective itself (not just the implementation) is undefined there ^[raw/articles/agentic-rl-token-in-token-out.md:474-476].

The workaround is agnostic to *which kind* of rewriting happened: find the last point in the rollout where the past was edited, freeze everything before it as prompt (zero loss mask — prefix preservation and BPE drift no longer apply to frozen text), and keep only the genuine sampled tail under the gradient ^[raw/articles/agentic-rl-token-in-token-out.md:478-480]. The cost scales with rewrite frequency: long trajectories with periodic compaction can leave you training on the final few hundred tokens out of tens of thousands sampled ^[raw/articles/agentic-rl-token-in-token-out.md:488-488]. (The article's Truncation discussion is cut off in the archived copy ^[raw/articles/agentic-rl-token-in-token-out.md:490-492].)

On the alternatives: a hand-coded per-family renderer (as in PrimeIntellect's `renderers` or `tinker-cookbook`) buys a unified API, `message_indices` loss masks, loud failure instead of silent drift, and compatibility with vendor APIs that only speak messages — real advantages when you don't control the inference endpoint ^[raw/articles/agentic-rl-token-in-token-out.md:420-464]. But for RL specifically, most of those guard against re-encoding bugs TITO never has, since TITO's only real requirement is the token-level prefix-preservation property ^[raw/articles/agentic-rl-token-in-token-out.md:466-466]. Related background: [[concepts/llm-rl-algorithms-ppo-dpo-grpo-marl-evolution-2026|RL algorithms]], [[concepts/tool-use-reasoning|tool-use reasoning]], and compaction practice in [[concepts/coding-agent-architecture|coding-agent architectures]].

## 实践启示

1. Audit your multi-turn RL loop for re-encoding first: if anywhere between sampling and backprop a decoded string goes back through `encode`/`apply_chat_template`, your gradients are unreliable even when losses look healthy ^[raw/articles/agentic-rl-token-in-token-out.md:21-29,190-190].
2. Switch to a buffer-based rollout: append sampled ids and tokenized tool responses to one stream, build the assistant-token loss mask incrementally at append time, and never re-render ^[raw/articles/agentic-rl-token-in-token-out.md:198-244].
3. Implement the tool-response delta (~10 lines, shared across all model families): render a dummy prefix ending in a tool call twice, take `full[len(prefix):]`, and append by id — no per-family renderer needed ^[raw/articles/agentic-rl-token-in-token-out.md:250-279,452-458].
4. Run the 12-line prefix-preservation property test on every new model the day it ships, and pin the one-line Jinja fix for Qwen3-style templates that condition rendering on `loop.last` ^[raw/articles/agentic-rl-token-in-token-out.md:297-316,407-414].
5. When your agent framework compacts context or strips thinking blocks mid-rollout, freeze everything before the last rewrite as a zero-loss prompt and train only on the post-rewrite tail — and budget for the fact that frequent rewrites shrink that tail dramatically ^[raw/articles/agentic-rl-token-in-token-out.md:474-488].
6. Reserve per-model renderer libraries for settings where you don't control the token-level loop (vendor message-only APIs) or want loud, debuggable failures — don't adopt them just to solve a re-encoding problem TITO eliminates by construction ^[raw/articles/agentic-rl-token-in-token-out.md:416-466].

## 相关实体
- [[entities/claude-code开发负责人-为何放弃rag而选择agentic-search]]
- [[entities/skill-os-learning-skill-curation-self-evolving-agents]]
- [[entities/hermes-agent-deep-dive]]
- [[entities/baixing-ontoz-enterprise-ontology-multi-agent]]
- [[entities/yann-dubois-openai-post-training-interview]]
- [[moc/reinforcement-learning-rlhf|MOC]]

→ [[raw/articles/agentic-rl-token-in-token-out|原文存档]] ^[raw/articles/agentic-rl-token-in-token-out.md]
