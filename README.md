## Hi, I'm Aditya Gupta

AI engineer working on agentic systems, retrieval and LLM applications for healthcare and fintech. I build production pipelines end to end: data extraction, RAG, multi-agent orchestration, evaluation and deployment. I also contribute bug fixes to open-source AI/ML libraries.

**Currently**
- Data Scientist at **Martlet AI**, building clinical document classification and an AI assistant for medical coders and physicians.
- Co-founder and CTO of **Causal Markets**, building AI analytics and agent tooling for prediction-market traders.
- Contributing to open-source AI/ML projects: docling, sentence-transformers, MTEB, txtai, PEFT and more ([full log](https://github.com/MaiAditya/oss-contributions)).

### Open-source contributions

<!-- oss-contributions:start -->

80 merged, 30 in review across 40 repositories. Full log with commits and diffs: [MaiAditya/oss-contributions](https://github.com/MaiAditya/oss-contributions)

| Project | PR | What I fixed |
|---|---|---|
| [docling-project/docling-core](https://github.com/docling-project/docling-core) | [#1059](https://github.com/docling-project/docling-core/pull/1059) | Wrapped additional `InlineGroup` children of a `TextItem` in `<text>`, leaving first-group nesting unchanged. |
| [Unstructured-IO/unstructured](https://github.com/Unstructured-IO/unstructured) | [#4816](https://github.com/Unstructured-IO/unstructured/pull/4816) | Added the caption to the first chunk's text and HTML, reduced its row budget, and restored it when reconstructing tables. |
| [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) | [#4679](https://github.com/agentscope-ai/agentscope/pull/4679) | Raised a `RuntimeError` for non-terminal finish reasons, matching streaming mode, and added a test. |
| [embeddings-benchmark/mteb](https://github.com/embeddings-benchmark/mteb) | [#5897](https://github.com/embeddings-benchmark/mteb/pull/5897) | Excluded queries without reranking candidates in the shared retrieval filter, after maintainer review. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1946](https://github.com/neuml/txtai/pull/1946) | Required at least one object under the prefix when checking an index path, via a new `objects()` helper. |
| [PostHog/posthog-python](https://github.com/PostHog/posthog-python) | [#1400](https://github.com/PostHog/posthog-python/pull/1400) | Read `custom.name` and `custom.input` from streamed deltas when there is no `function`, matching the non-streamed shape. |
| [PostHog/posthog-python](https://github.com/PostHog/posthog-python) | [#1390](https://github.com/PostHog/posthog-python/pull/1390) | Read `tools` from dict configs too, with the same credential masking as typed tools. |
| [comet-ml/opik](https://github.com/comet-ml/opik) | [#10103](https://github.com/comet-ml/opik/pull/10103) | Joined streamed `reasoning_content` deltas into `message.reasoning_content` of the aggregated response. |
| [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | [#9634](https://github.com/crewAIInc/crewAI/pull/9634) | Passed `base_url or api_base` to `_resolve_base_url`, so `api_base` now overrides env vars and defaults. |
| [reflex-dev/reflex](https://github.com/reflex-dev/reflex) | [#7882](https://github.com/reflex-dev/reflex/pull/7882) | Made `add_page` raise `RouteValueError` for routes that match the same URLs, including plugin-contributed pages. |
| [StarTrail-org/LEANN](https://github.com/StarTrail-org/LEANN) | [#550](https://github.com/StarTrail-org/LEANN/pull/550) | Passed the `passage_id_scheme` stored in `meta.json` as `--id-scheme` when reconstructing build arguments. |
| [deepset-ai/haystack-core-integrations](https://github.com/deepset-ai/haystack-core-integrations) | [#4399](https://github.com/deepset-ai/haystack-core-integrations/pull/4399) | Read `usage` from stream events, in a final chunk with choices or a trailing one without, into `meta["usage"]`. |
| [reflex-dev/reflex](https://github.com/reflex-dev/reflex) | [#7891](https://github.com/reflex-dev/reflex/pull/7891) | Resolved the script directory and traceback file paths in `_raised_in_env_py()` before comparing them. |
| [Arize-ai/openinference](https://github.com/Arize-ai/openinference) | [#4377](https://github.com/Arize-ai/openinference/pull/4377) | Recorded cached, cache-write and reasoning token counts from `usage` details as span attributes, skipping missing values. |
| [weaviate/weaviate-python-client](https://github.com/weaviate/weaviate-python-client) | [#2272](https://github.com/weaviate/weaviate-python-client/pull/2272) | Read the `xai` and `deepseek` metadata fields and added their types to the `GenerativeMetadata` union. |
| [PostHog/posthog-python](https://github.com/PostHog/posthog-python) | [#1353](https://github.com/PostHog/posthog-python/pull/1353) | Set `$ai_cache_reporting_exclusive` to `False` for OpenAI-shaped usage, as the Gemini wrapper already does. |
| [comet-ml/opik](https://github.com/comet-ml/opik) | [#10118](https://github.com/comet-ml/opik/pull/10118) | Treated a model name without `/` as provider `openai`, as DSPy does, and kept splitting prefixed names. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1794](https://github.com/neuml/txtai/pull/1794) | Set `stop_strings` next to the tokenizer in `HFLLM.parameters` and extended `testStop` to cover both paths. |
| [embeddings-benchmark/mteb](https://github.com/embeddings-benchmark/mteb) | [#6105](https://github.com/embeddings-benchmark/mteb/pull/6105) | Looked up static prompts in `prompts_dict` with `get_prompt`, as `OpenAIAPITokenEmbedWrapper` does. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1789](https://github.com/neuml/txtai/pull/1789) | Joined translated lines and chunks of the same input with a space, in plain and `showmodels` output. |
| [comet-ml/opik](https://github.com/comet-ml/opik) | [#9708](https://github.com/comet-ml/opik/pull/9708) | Logged the whole message and `finish_reason`, and filled span usage from `response.usage` with the OpenAI parser. |
| [deepset-ai/haystack](https://github.com/deepset-ai/haystack) | [#13693](https://github.com/deepset-ai/haystack/pull/13693) | Joined whitespace-only chunks to their neighbours and kept sentence chunks within `split_length`. |
| [lmnr-ai/lmnr-python](https://github.com/lmnr-ai/lmnr-python) | [#438](https://github.com/lmnr-ai/lmnr-python/pull/438) | Recorded `**kwargs` as a dict under its own parameter name when a key collides, leaving other calls unchanged. |
| [openlit/openlit](https://github.com/openlit/openlit) | [#1953](https://github.com/openlit/openlit/pull/1953) | Mapped leading positional arguments onto `model`, `messages` and `input` when building telemetry. |
| [huggingface/sentence-transformers](https://github.com/huggingface/sentence-transformers) | [#4449](https://github.com/huggingface/sentence-transformers/pull/4449) | Moved the retrieval usage snippet to the base model card class so sparse cards use `encode_query` and `encode_document`. |
| [pipecat-ai/pipecat](https://github.com/pipecat-ai/pipecat) | [#6902](https://github.com/pipecat-ai/pipecat/pull/6902) | Called `_push_transcription_finalized()` for an empty committed transcript, as the Deepgram services do. |
| [deepset-ai/haystack-core-integrations](https://github.com/deepset-ai/haystack-core-integrations) | [#4303](https://github.com/deepset-ai/haystack-core-integrations/pull/4303) | Added `length` to `FINISH_REASON_MAPPING` so streaming and non-streaming replies report it, with a parametrized test. |
| [reflex-dev/reflex](https://github.com/reflex-dev/reflex) | [#7893](https://github.com/reflex-dev/reflex/pull/7893) | Added `EventCallback` overloads to `EventDecorator.__call__` and `EventNamespace.__new__`, and removed the test ignores. |
| [reflex-dev/reflex](https://github.com/reflex-dev/reflex) | [#7892](https://github.com/reflex-dev/reflex/pull/7892) | Named the trusted `X-Forwarded-Proto` in the warning and added a hint for the scheme mismatch case. |
| [reflex-dev/reflex](https://github.com/reflex-dev/reflex) | [#7867](https://github.com/reflex-dev/reflex/pull/7867) | Made the deprecation warning name every affected method once. |
| [huggingface/sentence-transformers](https://github.com/huggingface/sentence-transformers) | [#4431](https://github.com/huggingface/sentence-transformers/pull/4431) | Changed the documented pattern to `sub_modules\.query\.`, updated the docstrings, and added a regression test. |
| [roboflow/supervision](https://github.com/roboflow/supervision) | [#3061](https://github.com/roboflow/supervision/pull/3061) | Made `labels` optional, giving `class_id=None`, and kept `(N, H, W)` masks unsqueezed. |
| [Arize-ai/phoenix](https://github.com/Arize-ai/phoenix) | [#18129](https://github.com/Arize-ai/phoenix/pull/18129) | Passed the messages positionally and read trace dict keys, computing latency from `start_time` and `end_time`. |
| [huggingface/diffusers](https://github.com/huggingface/diffusers) | [#15307](https://github.com/huggingface/diffusers/pull/15307) | Swapped the halves only in `lora_B` (and the Flux Control `lora_B.bias`) in both converters, with a test for each. |
| [Arize-ai/openinference](https://github.com/Arize-ai/openinference) | [#4405](https://github.com/Arize-ai/openinference/pull/4405) | Mapped `usage.cached_tokens` to `llm.token_count.prompt_details.cache_read` for chat, chat stream and embed spans. |
| [roboflow/supervision](https://github.com/roboflow/supervision) | [#2965](https://github.com/roboflow/supervision/pull/2965) | Returned the `-1` sentinel for the no-target cases and added a test against pycocotools. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1653](https://github.com/neuml/txtai/pull/1653) | Made `cleanthink` also remove text up to a bare closing `</think>` tag, and added a test. |
| [PostHog/posthog-python](https://github.com/PostHog/posthog-python) | [#1299](https://github.com/PostHog/posthog-python/pull/1299) | Subtracted reasoning from `output_tokens` for Gemini only when the output already includes it. |
| [comet-ml/opik](https://github.com/comet-ml/opik) | [#9548](https://github.com/comet-ml/opik/pull/9548) | Capped the n-gram order at the shorter text's length so only orders both sides can produce are averaged. |
| [huggingface/sentence-transformers](https://github.com/huggingface/sentence-transformers) | [#4420](https://github.com/huggingface/sentence-transformers/pull/4420) | Made `prompt` and `task` reserved column names for the CrossEncoder trainer, so such datasets now fail with a clear error. |
| [PostHog/posthog-python](https://github.com/PostHog/posthog-python) | [#1287](https://github.com/PostHog/posthog-python/pull/1287) | Fell back to `span_data.usage` when the response span has no `Response` object. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1648](https://github.com/neuml/txtai/pull/1648) | Stopped forwarding `stream` and `maxlength` to `search()` and `workflow()`, and sent streamed string results as one chunk. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1640](https://github.com/neuml/txtai/pull/1640) | Added `OpenAI` LLM and vectors providers on the OpenAI client, with LiteLLM still checked first in autodetect. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1638](https://github.com/neuml/txtai/pull/1638) | Forwarded any parameter that is not `None` in the LLM and RAG routers, so `False` reaches the pipeline. |
| [medplum/medplum](https://github.com/medplum/medplum) | [#11539](https://github.com/medplum/medplum/pull/11539) | Mapped Act status through `PROCEDURE_STATUS_MAPPER` and mapped `active` to `in-progress`, with tests. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1624](https://github.com/neuml/txtai/pull/1624) | Set the configured `name` and `description` on tools built by `smolagents.tool`, keeping the function values if unset. |
| [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | [#9595](https://github.com/crewAIInc/crewAI/pull/9595) | Opted `SaveArtifactTool` out of caching with `_never_cache_function`, so each call saves a new version. |
| [reflex-dev/reflex](https://github.com/reflex-dev/reflex) | [#7880](https://github.com/reflex-dev/reflex/pull/7880) | Added `_forwarded_client_ip()` to strip ports and brackets, normalise addresses and fall back to the peer address if invalid. |
| [Arize-ai/openinference](https://github.com/Arize-ai/openinference) | [#4416](https://github.com/Arize-ai/openinference/pull/4416) | Mapped cached prompt and cache creation tokens to `llm.token_count.prompt_details.cache_read` and `cache_write` when non-zero. |
| [huggingface/sentence-transformers](https://github.com/huggingface/sentence-transformers) | [#4410](https://github.com/huggingface/sentence-transformers/pull/4410) | Replaced constructor `assert`s with `ValueError`s for empty input, length mismatch and non-0/1 binary labels. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1621](https://github.com/neuml/txtai/pull/1621) | Caught the `smolagents` exception in `ToolFactory.createtool` so the docstring fallback runs, and added tests. |
| [Arize-ai/openinference](https://github.com/Arize-ai/openinference) | [#4367](https://github.com/Arize-ai/openinference/pull/4367) | Recorded `cached_tokens` and `reasoning_tokens` as span attributes, matching the groq instrumentor. |
| [huggingface/sentence-transformers](https://github.com/huggingface/sentence-transformers) | [#4354](https://github.com/huggingface/sentence-transformers/pull/4354) | Used the untruncated embedding dimension in `MatryoshkaLoss` and `EmbedDistillLoss`. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1602](https://github.com/neuml/txtai/pull/1602) | Returned an empty result per query in the Faiss ANN backend's `search` when the limit is 0, and added dense and hybrid tests. |
| [embeddings-benchmark/mteb](https://github.com/embeddings-benchmark/mteb) | [#5929](https://github.com/embeddings-benchmark/mteb/pull/5929) | Materialized `models` and `tasks` into lists once at entry so iterators and empty inputs work. |
| [PostHog/posthog-python](https://github.com/PostHog/posthog-python) | [#1277](https://github.com/PostHog/posthog-python/pull/1277) | Matched the project root on directory boundaries: the path equals the root or starts with the root plus `os.sep`. |
| [embeddings-benchmark/mteb](https://github.com/embeddings-benchmark/mteb) | [#5906](https://github.com/embeddings-benchmark/mteb/pull/5906) | Added an `evaluated_splits` argument to `save_to_cache` so only subsets that were actually run get run settings. |
| [huggingface/sentence-transformers](https://github.com/huggingface/sentence-transformers) | [#4397](https://github.com/huggingface/sentence-transformers/pull/4397) | Resolved the default similarity function names on each call and rebuilt the CSV headers when they changed. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1592](https://github.com/neuml/txtai/pull/1592) | Pinned `llama-cpp-python==0.3.36` in the Windows dependency step of the build workflow. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1579](https://github.com/neuml/txtai/pull/1579) | Added `Cluster.limit` to slice merged results by the query's `LIMIT`, falling back to the request limit. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1577](https://github.com/neuml/txtai/pull/1577) | Added `Indexes.implements` and checked subindex ANNs up front so these calls raise `NotImplementedError` first. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1571](https://github.com/neuml/txtai/pull/1571) | Added `case` keywords as conditionals and stopped treating the token after `and`/`or` as an alias. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1569](https://github.com/neuml/txtai/pull/1569) | Moved `null` from `Token.OPERATORS` to the literals, next to `true` and `false`. |
| [PostHog/posthog-python](https://github.com/PostHog/posthog-python) | [#1267](https://github.com/PostHog/posthog-python/pull/1267) | Marked the resolved `exc_info` as captured and skipped already-marked ones in `Client` and `AsyncClient`. |
| [huggingface/sentence-transformers](https://github.com/huggingface/sentence-transformers) | [#4383](https://github.com/huggingface/sentence-transformers/pull/4383) | Added the main similarity to the STS and triplet evaluators, and made IR evaluators raise a `ValueError` at construction. |
| [PostHog/posthog-python](https://github.com/PostHog/posthog-python) | [#1256](https://github.com/PostHog/posthog-python/pull/1256) | Appended output blocks and tool results per generation and promoted queued input at the next `message_start`. |
| [huggingface/peft](https://github.com/huggingface/peft) | [#4157](https://github.com/huggingface/peft/pull/4157) | Fixed BOFT kernel shapes and made OFT Conv2d rotate the weight in forward, matching its merged output. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1561](https://github.com/neuml/txtai/pull/1561) | Routed a `[` after an operator to `bracket()` in `compound()` so these expressions translate correctly. |
| [reflex-dev/reflex](https://github.com/reflex-dev/reflex) | [#7866](https://github.com/reflex-dev/reflex/pull/7866) | Split strings by Unicode code points when the separator is empty, including runtime separators. |
| [embeddings-benchmark/mteb](https://github.com/embeddings-benchmark/mteb) | [#5880](https://github.com/embeddings-benchmark/mteb/pull/5880) | Returned an empty `ModelResult` with the model name and revision, without loading the model. |
| [embeddings-benchmark/mteb](https://github.com/embeddings-benchmark/mteb) | [#5879](https://github.com/embeddings-benchmark/mteb/pull/5879) | Filtered cached and merged results to the task's splits and subsets after saving, leaving the cache file intact. |
| [docling-project/docling](https://github.com/docling-project/docling) | [#5244](https://github.com/docling-project/docling/pull/5244) | Joined the section label and title into one heading, e.g. `## 1. Introduction`. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1550](https://github.com/neuml/txtai/pull/1550) | Counted nested parentheses in function arguments so each function ends at its own closing paren. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1535](https://github.com/neuml/txtai/pull/1535) | Split signs from operators when tokenizing SQL. |
| [embeddings-benchmark/mteb](https://github.com/embeddings-benchmark/mteb) | [#5870](https://github.com/embeddings-benchmark/mteb/pull/5870) | Added euclidean and manhattan support to `AbsEncoder` and a memory-bounded chunked `manhattan_sim`. |
| [docling-project/docling](https://github.com/docling-project/docling) | [#5283](https://github.com/docling-project/docling/pull/5283) | Added `<preformat>` and `<code>` blocks as code items, keeping line breaks and the code language. |
| [embeddings-benchmark/mteb](https://github.com/embeddings-benchmark/mteb) | [#5864](https://github.com/embeddings-benchmark/mteb/pull/5864) | Delegated pairwise similarity to the sentence-transformers model's own `similarity_pairwise`. |
| [huggingface/sentence-transformers](https://github.com/huggingface/sentence-transformers) | [#4313](https://github.com/huggingface/sentence-transformers/pull/4313) | Scored paraphrase mining with the model's own similarity function. |
| [docling-project/docling](https://github.com/docling-project/docling) | [#5078](https://github.com/docling-project/docling/pull/5078) | Kept image-only tables as pictures with their labels and captions. |
| [neuml/txtai](https://github.com/neuml/txtai) | [#1523](https://github.com/neuml/txtai/pull/1523) | Made each `similar()` clause keep its own number of results when clauses are batched. |

<!-- oss-contributions:end -->

### Experience

**Data Scientist, Martlet AI** · Jun 2026 – present
- Production agentic architecture combining classical ML and deep learning to identify and classify medical documents for patient charts (93.58% accuracy).
- AI assistant for medical coders and physicians to explore patient cohorts, clinical histories and coding workflows in natural language.
- Both systems are deployed with US pharmaceutical companies and healthcare organisations.

**Co-founder and CTO, Causal Markets** · Jan 2026 – present
- AI analytics, agentic automation and trading-intelligence products for prediction-market traders: 100+ DAU and 524+ users within weeks of launch.
- Three AI microtools (insider-trading detection, copy-trading intelligence, wallet analytics) serving 1,500+ users in the Polymarket community.
- Selected for Entrepreneur First, Antler founder cohorts and the Polymarket Builder Program.

**Jr. Data Scientist, John Snow Labs** · Jan 2025 – Jan 2026
- Multimodal agentic pipeline extracting images, tables and text from medical research PDFs for downstream NLP, retrieval and QA.
- LLM-powered SQL QueryBot over the OMOP clinical database using MCP, for natural-language querying of patient data.
- Reinforcement-learning-based guardrails framework against prompt-injection attacks, shipped as a private installable module.
- AI orchestration with Pydantic-AI, OpenAI APIs and Hugging Face models for RAG and structured generation.

**Co-founder and CTO, SummonLM** · Aug 2025 – Dec 2025
- AI-powered GEO automation and agentic content intelligence; 15+ product development contracts in the first months.

**ML Engineer Intern, Nurix AI** · Jul 2024 – Dec 2024
- LLM-powered agentic chatbot with Temporal and Conductor orchestration (20% faster responses).
- RAG-based agentic framework for API management (95% accuracy) using better chunking and re-ranking.
- Custom Airbyte source connector used in 10+ projects; copilot tools handling 80% of customer queries.

### Education

**Indian Institute of Technology, Roorkee** · 2020 – 2024
B.Tech, Metallurgical and Materials Engineering · CGPA 8.00/10

### Skills

- **Languages:** Python, C++, SQL
- **AI/ML:** PyTorch, TensorFlow, Hugging Face, LangChain, Pydantic-AI, RAG, agentic and multi-agent systems, LLM evaluation and guardrails
- **Models and APIs:** OpenAI, Claude, Gemini, Mistral, Llama
- **Infrastructure:** AWS, Google Cloud, Docker, Redis, Temporal, Airbyte

### Contact

[LinkedIn](https://www.linkedin.com/in/aditya-gupta-b0ab75200/) · [GitHub](https://github.com/MaiAditya)
