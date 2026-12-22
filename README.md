### Rahul Bansal

Engineering leader and applied AI architect who still builds. 20 years across India and Southeast Asia: fintech, payments, AML, privacy, and now production AI.

These days I build retrieval and agent systems, and I measure them: most projects below come with a benchmark you can rerun.

**Case studies**
- [From monthly to daily sanctions screening](https://rahulbansalc6414.github.io/aml-screening/): AML re-screening taken from 318 to 3,906 customers per second (12x), 80M customers in 5 h 33 min with identical alerts. Each fix moved the bottleneck: search, database, compute.

**Open source**
- [whowhen-rag](https://github.com/rahulbansalc6414/whowhen-rag): finds the "who" and "when" in a RAG question and turns them into metadata filters (SQL, Chroma, Qdrant). A free regex runs first, a cheap classifier second, and your LLM only when one of them says yes. On PyPI: `pip install whowhen-rag`.
- [llama_index #24319](https://github.com/run-llama/llama_index/pull/24319): Notion reader fix: paginate block children, read table rows and mentions.

**Benchmarks and experiments**
- [jev-as-a-guardrail](https://github.com/rahulbansalc6414/jev-as-a-guardrail): a small classification model vs Claude Haiku as input guardrails, on 1,500 jailbreak, evasion and benign prompts.
- [jev-imdb-benchmark](https://github.com/rahulbansalc6414/jev-imdb-benchmark): sentiment, spoilers and quality on 5,000 IMDB reviews in one call, for $0.14.
- [sql-agent-security](https://github.com/rahulbansalc6414/sql-agent-security): five progressively hardened LLM SQL agents against five kinds of prompt injection.
- [rag-chunking-comparison](https://github.com/rahulbansalc6414/rag-chunking-comparison): fixed, recursive and semantic chunking compared on SQuAD and QuALITY.

[Case studies](https://rahulbansalc6414.github.io) · [LinkedIn](https://www.linkedin.com/in/rahulbansalprofessional)
