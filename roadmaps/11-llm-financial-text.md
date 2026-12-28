# Track LLM — LLMs & NLP for Financial Text (~26 weeks: 9 core + 17 advanced/expert)

> Directories: `data-platform/crawlers/` + `data-platform/text/` (owned by DP-16..DP-21), `ml-platform/llm/` (models, extraction, RAG, agents), `quant/` (text signals) · Back to [master roadmap](../ROADMAP.md)

Goal: turn unstructured financial text — annual/quarterly reports (10-K, 10-Q, Vietnamese BCTC), earnings-call transcripts, filings, press releases and news — into **verified structured data**, **searchable knowledge** and **point-in-time-correct signals**, using classical NLP and LLMs, without letting hallucinations or look-ahead bias leak into research.

**Prerequisites:** DP-16..DP-18 (document crawlers, registry, processing pipeline), DP-19 (point-in-time fundamentals, for LLM-8), DP-8 (feature store), QR-3 (signal evaluation), ML-1/ML-5 (leakage, experiment tracking). Self-hosting milestones use GPU-4, GPU-7, GPU-12.

**Levels:** Core (LLM-1..LLM-6) → Advanced (LLM-7..LLM-11) → Expert (LLM-12..LLM-15). Core gives you a reliable extraction pipeline with an eval harness; Advanced turns text into searchable knowledge and tradable signals; Expert is fine-tuning, self-hosted serving and multimodal documents.

**Ground rules for the whole track**

- Every number an LLM produces must be **traceable to a source span** and **validated** (against XBRL or accounting identities) before it enters the data platform.
- Every document carries a **publication / availability timestamp**; nothing is used before it was public.
- Documents are **untrusted input** — they can contain prompt injection. LLM outputs never trigger orders directly.
- Respect source terms: SEC EDGAR fair-access rules, transcript/news licensing.

## Target metrics

| Area | Core target | Advanced/Expert target |
|---|---|---|
| Filing ingestion completeness (chosen universe, chosen years) | ≥ 99% of filings indexed | 100% with gap report |
| Point-in-time correctness | Every doc has acceptance/publication timestamp | Automated test: 0 features use docs before their availability time |
| Financial statement extraction (field-level, vs XBRL ground truth) | ≥ 95% exact within rounding | ≥ 99% |
| Hallucinated numbers (number not present in source) | 0 on golden set | 0 on golden set + monitored in production |
| Citation faithfulness (claim supported by cited span) | ≥ 90% | ≥ 97% |
| RAG retrieval recall@10 on filing QA set | — | ≥ 90% |
| FinanceBench-style QA accuracy (your subset) | baseline measured | +20 pts over naive prompting |
| Cost per 10-K processed (extraction + summary) | measured | reduced ≥ 3× via caching/batching/smaller models |
| Self-hosted throughput (open-weight model, GPU) | — | measured tokens/s, cost vs API documented |
| Text signal quality | IC measured | OOS rank IC t-stat ≥ 3 after LLM-9 bias controls |

---

## LLM-1 — Financial text domain & data sources [Core] (~1 week)

**Concepts**
- Document types: 10-K, 10-Q, 8-K, proxy (DEF 14A), 20-F; earnings releases; earnings-call transcripts; news; Vietnamese BCTC (quarterly/annual, audited vs unaudited, consolidated vs parent)
- Structure of an annual report: business, risk factors, MD&A, financial statements, notes
- XBRL / inline XBRL as machine-readable ground truth for US filings
- Timestamps: period end vs filing date vs acceptance datetime vs when *you* could have downloaded it

Crawling, raw storage and the document registry are owned by the data platform (**DP-16..DP-18**). This milestone is about understanding the documents and choosing what to work on.

**Build**
- [ ] Choose the research universe (e.g. ~50 US issuers + VN30) and periods; feed it to the DP-17 crawlers
- [ ] Read 3 full 10-Ks and 3 BCTC end to end; write an annotated "anatomy" note in `docs/` (sections, where key numbers live, notes that change interpretation)
- [ ] List target fields for extraction (LLM-5) and which ones XBRL already provides exactly
- [ ] Hand-label a first golden sample (10 documents) for LLM-2/LLM-5/LLM-6

**Verify**
- [ ] DP-17 coverage report for your universe meets its target before starting LLM-2

**Stretch**
- 8-K event classification by item number; map Vietnamese disclosure types to the same event taxonomy

**Read**
- SEC, *EDGAR* developer resources and fair-access policy
- SEC, *Inline XBRL* / *Financial Statement Data Sets* documentation
- Gentzkow, Kelly, Taddy, "Text as Data" (Journal of Economic Literature, 2019)

**Exit criteria:** 5 years of 10-K/10-Q for ~50 US issuers plus BCTC for ~10 Vietnamese issuers indexed with point-in-time timestamps.

## LLM-2 — Document parsing & segmentation [Core] (~2 weeks)

**Concepts**
- HTML / iXBRL vs PDF vs scanned PDF; why tables are the hard part
- Section segmentation (Item 1A Risk Factors, Item 7 MD&A, notes); boilerplate detection
- OCR for scanned Vietnamese reports; diacritics and number formats (`1.234.567` vs `1,234,567`, units "triệu đồng" / "tỷ đồng")

**Build**
- [ ] HTML/iXBRL parser → clean text + section tree + tables
- [ ] PDF pipeline: text layer extraction, table extraction, OCR fallback for scanned pages
- [ ] Section classifier (regex + heuristics first, model later) for 10-K items
- [ ] Number normaliser: locale, parentheses negatives, scale words ("in thousands", "triệu đồng")
- [ ] Store parsed docs as Parquet: one row per section/chunk with offsets back to the raw file

**Verify**
- [ ] Section segmentation accuracy on 30 hand-labelled filings ≥ 95%
- [ ] Table extraction: balance-sheet totals parsed for ≥ 90% of a 50-document sample
- [ ] Round-trip: every chunk's offsets point to the exact source text

**Stretch**
- Layout-aware parsing (reading order, multi-column pages)

**Read**
- Jurafsky & Martin, *Speech and Language Processing* (3rd ed. draft) — tokenisation, text normalisation
- Loughran & McDonald, "Textual Analysis in Accounting and Finance: A Survey" (Journal of Accounting Research, 2016)

**Exit criteria:** any ingested filing can be queried by section with exact offsets to the source.

## LLM-3 — Classical NLP baselines [Core] (~2 weeks)

**Concepts**
- Dictionary methods; why generic sentiment dictionaries fail in finance ("liability", "tax", "cost")
- Bag-of-words, TF-IDF, document similarity
- Transformer encoders for finance (FinBERT)
- Event studies: abnormal returns around filing / announcement dates

**Build**
- [ ] Loughran–McDonald dictionary tone (negative, uncertainty, litigious) per section
- [ ] TF-IDF + logistic regression classifier (e.g. positive/negative earnings release)
- [ ] FinBERT sentiment on sentences; aggregate per document
- [ ] Year-over-year similarity of 10-K sections ("Lazy Prices"-style change score)
- [ ] Event-study harness: CAR over [−1, +5] days around filing dates

**Verify**
- [ ] Reproduce the sign of the Lazy Prices effect (low similarity → lower future returns) on your sample, or document why not
- [ ] Every feature computed only from docs available at its timestamp

**Stretch**
- Readability metrics (Fog index) and their relation to earnings persistence

**Read**
- Loughran & McDonald, "When Is a Liability Not a Liability? Textual Analysis, Dictionaries, and 10-Ks" (Journal of Finance, 2011)
- Cohen, Malloy, Nguyen, "Lazy Prices" (Journal of Finance, 2020)
- Araci, "FinBERT: Financial Sentiment Analysis with Pre-trained Language Models" (2019)
- Ke, Kelly, Xiu, "Predicting Returns with Text Data" (2019)

**Exit criteria:** classical text features with IC and event-study results — the baseline every LLM method must beat.

## LLM-4 — LLM fundamentals & API engineering [Core] (~1 week)

**Concepts**
- Tokens, context windows, sampling (temperature), determinism limits
- Prompting: instructions, few-shot, decomposition; structured output (JSON schema), tool/function calling
- Cost model: input vs output tokens, prompt caching, batch processing
- API models vs open-weight models; when each fits

**Build**
- [ ] Provider-agnostic LLM client in `ml-platform/llm/`: retries, timeouts, rate limits, token and cost accounting, response caching keyed by (model, prompt hash)
- [ ] Prompt templates versioned in git; every call logs model id + prompt version
- [ ] Structured-output helper: schema → validated pydantic object, retry on validation failure
- [ ] Local open-weight model runner (llama.cpp or vLLM) behind the same interface
- [ ] API keys via env / secret store only (INF-5)

**Verify**
- [ ] Cost dashboard per job (INF-7)
- [ ] Same input + cached response → identical output; uncached runs measured for variance

**Stretch**
- Batch API path for bulk backfills

**Read**
- Your LLM provider's documentation on structured outputs, tool use, prompt caching and batching
- Vaswani et al., "Attention Is All You Need" (2017)

**Exit criteria:** one client used by every later milestone, with cost and versioning tracked.

## LLM-5 — Structured extraction from financial reports [Core] (~2 weeks)

**Concepts**
- Extraction as a schema-filling problem; grounding every value in a source span
- Validation layers: schema → units/scale → accounting identities → cross-check with XBRL
- Non-GAAP KPIs and guidance (not in XBRL) — where LLMs add real value

**Build**
- [ ] Schemas: income statement, balance sheet, cash-flow core lines; KPIs; forward guidance (metric, period, low/high, verbatim quote)
- [ ] Extraction pipeline: section retrieval → LLM structured output → span citation (char offsets)
- [ ] Validators: assets = liabilities + equity; subtotals sum; sign conventions; period alignment; scale consistency
- [ ] US: cross-check against XBRL company facts; flag disagreements for review
- [ ] Vietnamese BCTC: map VAS line items (e.g. mã số 270 "Tổng cộng tài sản") to the common schema
- [ ] Review queue for flagged extractions; human-approved fixes become golden data

**Verify**
- [ ] Field-level accuracy vs XBRL per target metrics
- [ ] 0 numbers that do not appear (after normalisation) in the cited span
- [ ] Guidance extraction precision/recall on 50 hand-labelled earnings releases

**Stretch**
- Segment-level data (revenue by segment/geography) from notes

**Read**
- Chen et al., "FinQA: A Dataset of Numerical Reasoning over Financial Data" (EMNLP 2021)
- IFRS / VAS (Vietnamese Accounting Standards) statement formats — official templates

**Exit criteria:** validated fundamentals and guidance tables for your universe, each value linked to its source span.

## LLM-6 — Evaluation harness [Core] (~1 week)

**Concepts**
- Golden datasets; field-level vs document-level metrics; numeric tolerance
- LLM-as-judge: useful for faithfulness checks, dangerous as sole metric
- Regression testing for prompts and models

**Build**
- [ ] Golden sets: extraction (from LLM-5 reviews), QA over filings, summarisation faithfulness
- [ ] `qf llm eval` command: runs a model/prompt version over golden sets, outputs metrics JSON
- [ ] CI job on a small golden subset; full eval nightly
- [ ] Results logged to MLflow (ML-5) with model id, prompt version, cost

**Verify**
- [ ] Changing the prompt or model without re-running eval fails CI
- [ ] Judge agreement with human labels measured on 100 samples

**Stretch**
- Adversarial set: tables with unusual layouts, restatements, multi-currency reports

**Read**
- Islam et al., "FinanceBench: A New Benchmark for Financial Question Answering" (2023)
- Zheng et al., "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" (2023)

**Exit criteria:** no prompt or model change ships without an eval report.

## LLM-7 — RAG over filings and transcripts [Advanced] (~2 weeks)

**Concepts**
- Chunking by document structure, not fixed size; metadata filters
- Hybrid retrieval: BM25 + dense embeddings, reranking
- Point-in-time retrieval: the index must answer "as of date D"
- Citations and refusal when evidence is missing

**Build**
- [ ] Section-aware chunker with metadata (issuer, form, period, section, `available_at`)
- [ ] Vector store (pgvector or Qdrant) + BM25 index; hybrid scoring; cross-encoder reranker
- [ ] `as_of` filter enforced in the retrieval layer, not in prompts
- [ ] Answer generator with mandatory citations; "insufficient evidence" path
- [ ] Multilingual embeddings for Vietnamese documents

**Verify**
- [ ] Retrieval recall@10 and answer accuracy on the QA golden set
- [ ] Leakage test: queries as of D never retrieve docs with `available_at > D`
- [ ] Citation faithfulness meets target

**Stretch**
- Query decomposition for multi-hop questions (e.g. "compare gross margin trend of A vs B over 3 years")

**Read**
- Lewis et al., "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks" (NeurIPS 2020)
- Robertson & Zaragoza, "The Probabilistic Relevance Framework: BM25 and Beyond" (2009)
- Karpukhin et al., "Dense Passage Retrieval for Open-Domain Question Answering" (EMNLP 2020)

**Exit criteria:** point-in-time Q&A over your filing corpus with cited, evaluated answers.

## LLM-8 — Signals from text [Advanced] (~3 weeks)

**Concepts**
- What text can predict: earnings surprises, guidance revisions, risk changes, tone shifts, management evasiveness
- Signal timing: filings released after close vs intraday news; tradable timestamp
- Cross-sectional vs event-driven text signals

**Build**
- [ ] LLM-scored features: guidance change vs prior, tone of MD&A vs prior year, new/removed risk factors, Q&A evasiveness in earnings calls
- [ ] News headline scoring (DP-14 dataset) with LLM vs FinBERT vs dictionary
- [ ] Features written to the feature store (DP-8) with `available_at`
- [ ] Evaluate with QR-3 harness (IC, decay, turnover) and LLM-3 event studies
- [ ] Combine with price/microstructure features in ML-3/ML-9 models

**Verify**
- [ ] Every LLM feature beats or is reported against its LLM-3 baseline
- [ ] Results reported **only** on the bias-controlled sample from LLM-9

**Stretch**
- Supply-chain / peer propagation: news about company A as a signal for related company B

**Read**
- Lopez-Lira & Tang, "Can ChatGPT Forecast Stock Price Movements? Return Predictability and Large Language Models" (2023)
- Tetlock, "Giving Content to Investor Sentiment: The Role of Media in the Stock Market" (Journal of Finance, 2007)

**Exit criteria:** at least one text signal evaluated with the QR minimum evidence standards (or documented rejection).

## LLM-9 — Look-ahead bias & leakage in LLMs [Advanced] (~1 week)

**Concepts**
- Training-data contamination: a model trained on later data "knows" what happened to the company
- Entity memorisation: the model recognises the firm and the year even if you hide the outcome
- Distraction effects: anonymisation can change model behaviour

**Build**
- [ ] Record each model's training cutoff; only evaluate on documents published after it ("clean" OOS window)
- [ ] Anonymisation pipeline: replace company names, tickers, dates, product names
- [ ] Memorisation probe: ask the model to identify the company/year from an anonymised excerpt; measure hit rate
- [ ] Compare signal IC: pre-cutoff vs post-cutoff, named vs anonymised

**Verify**
- [ ] Report showing how much IC survives on post-cutoff data
- [ ] Backtests in BT/QR flag any LLM feature evaluated on pre-cutoff periods

**Stretch**
- Use a set of models with different cutoffs to estimate the contamination effect

**Read**
- Glasserman & Lin, "Assessing Look-Ahead Bias in Stock Return Predictions Generated by GPT Sentiment Analysis" (2023)
- López de Prado, *Advances in Financial Machine Learning* — backtest overfitting chapters (as the general framework)

**Exit criteria:** every LLM-based result in the repo states its contamination controls.

## LLM-10 — Research agents with tools [Advanced] (~2 weeks)

**Concepts**
- Tool-using agents: planning, tool calls, observation, stopping criteria
- Guardrails: read-only tools by default, budgets, human approval for anything that writes
- Agents as research assistants, not traders

**Build**
- [ ] Analyst agent with tools: RAG search (LLM-7), fundamentals SQL over DuckDB, `qf backtest run` (APP-4), chart generation
- [ ] Tasks: "write an earnings brief for X with sources", "screen universe for guidance cuts this quarter", "explain why backtest Y underperformed"
- [ ] Full trace logging (prompts, tool calls, results, cost) into the audit store (APP-7)
- [ ] Hard limits: max steps, max cost, no network beyond allow-listed tools, **no order-entry tools**

**Verify**
- [ ] Task-completion eval on 20 scripted research tasks; citation faithfulness on generated briefs
- [ ] Red-team: a document containing injected instructions does not change tool behaviour

**Stretch**
- Multi-agent: analyst + critic that checks every claim against sources

**Read**
- Yao et al., "ReAct: Synergizing Reasoning and Acting in Language Models" (ICLR 2023)
- Your LLM provider's documentation on tool use and agent design

**Exit criteria:** an agent produces sourced research briefs and backtest explanations within budget, with full traces.

## LLM-11 — LLMOps, security & governance [Advanced] (~1 week)

**Concepts**
- Indirect prompt injection via documents and news; data exfiltration through tools
- Prompt/model versioning, drift (provider model updates), reproducibility limits
- Licensing, PII, retention

**Build**
- [ ] Prompt registry with versions and linked eval results
- [ ] Input sanitisation + output validation; tool permission model
- [ ] Monitoring: cost, latency, validation-failure rate, judge-scored faithfulness on samples (INF-7)
- [ ] Model-update protocol: pin model ids; re-run full eval before switching
- [ ] Data-source licence register

**Verify**
- [ ] Prompt-injection test suite runs in CI
- [ ] Alert fires when validation-failure rate or cost per doc exceeds threshold

**Stretch**
- Canary documents to detect when a provider model changes behaviour

**Read**
- Greshake et al., "Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection" (2023)
- OWASP, *Top 10 for Large Language Model Applications*

**Exit criteria:** LLM pipelines are versioned, monitored and tested against injection like any other production service.

## LLM-12 — Fine-tuning & distillation [Expert] (~2 weeks)

**Concepts**
- When fine-tuning beats prompting (narrow, high-volume extraction) and when it doesn't
- LoRA / QLoRA; instruction tuning on your golden data; distillation from a large model to a small one

**Build**
- [ ] Training set from reviewed LLM-5 extractions + large-model outputs that passed validation
- [ ] QLoRA fine-tune of a small open-weight model for extraction / classification
- [ ] Compare accuracy, cost and latency vs the API model on the LLM-6 harness

**Verify**
- [ ] Fine-tuned small model within 2 pts of the large model on extraction accuracy, at ≥ 5× lower cost — or documented why not
- [ ] No test-set contamination (golden test docs excluded from training)

**Stretch**
- Domain-adaptive pre-training on filings (continued pre-training) — measure if it helps

**Read**
- Hu et al., "LoRA: Low-Rank Adaptation of Large Language Models" (2021)
- Dettmers et al., "QLoRA: Efficient Finetuning of Quantized LLMs" (2023)
- Wu et al., "BloombergGPT: A Large Language Model for Finance" (2023)

**Exit criteria:** a fine-tuned model in production for at least one high-volume task, justified by the eval harness.

## LLM-13 — Self-hosted LLM serving [Expert] (~2 weeks)

**Concepts**
- KV cache, PagedAttention, continuous batching, quantisation (INT8/INT4/FP8)
- Throughput vs latency; cost per million tokens self-hosted vs API

**Build**
- [ ] vLLM (or similar) deployment of an open-weight model on your GPU
- [ ] Integrate with the GPU handler (GPU-4/GPU-10) for scheduling alongside other GPU jobs, or isolate with MIG/MPS where available
- [ ] Bulk backfill jobs routed to self-hosted model; quality-critical jobs to API model
- [ ] Cost model: GPU-hours vs API tokens for your actual workloads

**Verify**
- [ ] Throughput (tokens/s) and p99 latency at several batch sizes
- [ ] Eval parity with the same model through another runtime

**Stretch**
- Speculative decoding; structured-output constrained decoding

**Read**
- Kwon et al., "Efficient Memory Management for Large Language Model Serving with PagedAttention" (SOSP 2023)
- Dao et al., "FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness" (2022)

**Exit criteria:** a measured, documented routing policy between self-hosted and API models.

## LLM-14 — Multimodal documents: tables, charts, scans [Expert] (~2 weeks)

**Concepts**
- Vision-language models for page images; table structure recognition
- When OCR + text model beats a vision model, and vice versa

**Build**
- [ ] Page-image pipeline for scanned BCTC and investor presentations
- [ ] Table extraction with a vision model vs LLM-2 parser; reconcile disagreements
- [ ] Chart reading (investor decks): extract plotted values with confidence

**Verify**
- [ ] Extraction accuracy on scanned documents within 3 pts of text-layer documents

**Stretch**
- Detect inconsistencies between narrative text and tables in the same report

**Read**
- Your vision-language model provider's documentation on document/PDF understanding
- Smock, Pesala, Abraham, "PubTables-1M: Towards Comprehensive Table Extraction from Unstructured Documents" (CVPR 2022)

**Exit criteria:** scanned and image-heavy reports go through the same validated extraction pipeline.

## LLM-15 — Company knowledge graph [Expert] (~2 weeks)

**Concepts**
- Entities and relations from text: customers, suppliers, competitors, subsidiaries, executives
- Entity resolution across filings, news and languages
- Graph-based retrieval and propagation signals

**Build**
- [ ] Relation extraction from 10-K business sections, notes and news (with citations)
- [ ] Entity resolution to issuer ids (CIK, ticker, Vietnamese stock code)
- [ ] Time-versioned graph store (edges valid from/to, DP-13 bitemporal ideas)
- [ ] Signals: customer–supplier momentum, peer shock propagation

**Verify**
- [ ] Precision of extracted relations on 100 hand-checked edges ≥ 90%
- [ ] Propagation signal evaluated with QR standards

**Stretch**
- GraphRAG-style summarisation over communities of related companies

**Read**
- Cohen & Frazzini, "Economic Links and Predictable Returns" (Journal of Finance, 2008)
- Edge et al., "From Local to Global: A Graph RAG Approach to Query-Focused Summarization" (2024)

**Exit criteria:** a point-in-time company graph used by at least one evaluated signal or RAG feature.

---

## Common pitfalls

- Trusting LLM numbers without validation — one wrong scale ("thousands" vs "millions") ruins a factor
- Using a document's period-end date instead of its availability timestamp → look-ahead bias
- Evaluating LLM signals on periods inside the model's training data
- Leaking the future through RAG (index has later docs, filter applied only in the prompt)
- Prompt changes without re-running eval; provider silently updating models
- Treating document content as instructions (prompt injection)
- Over-engineering: an LLM where a regex or XBRL lookup is exact and free
- Ignoring licensing of transcripts and news

## Deliverables & portfolio artifacts

- Point-in-time document registry and parsed corpus (US filings + Vietnamese BCTC)
- Validated fundamentals/guidance dataset with source citations
- `qf llm eval` harness and eval reports across models/prompts
- Point-in-time RAG system with citation-faithfulness metrics
- Research note: classical NLP vs LLM text signals, with look-ahead-bias controls
- Research agent demo producing sourced earnings briefs
- Cost/quality report: API vs fine-tuned vs self-hosted models

## Interview talking points

- How you validate LLM-extracted financial numbers (identities, XBRL cross-checks, span citations)
- Why LLM backtests on historical text are biased, and how you measured and controlled it
- Designing point-in-time RAG and proving it can't leak the future
- When a fine-tuned small model beats a frontier API model, with cost numbers
- Defending an LLM pipeline against prompt injection from untrusted documents
- A text signal that looked great and died after bias controls — what you learned
