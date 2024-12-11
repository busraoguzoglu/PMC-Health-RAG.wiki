Welcome to the PMC-Health-RAG wiki!

# Notes on Development

[PostgreSQL Pgvector Usage](https://github.com/busraoguzoglu/PMC-Health-RAG/wiki/PostgreSQL-Pgvector-Usage)

[Multimodality Design Decisions](https://github.com/busraoguzoglu/PMC-Health-RAG/wiki/Multimodality)

# Project Plan

**Done**
- Run the RAG code to test the demo. (21.10.2024)
- Gathered 5 articles as a starting point from PMC Public Access (13.11.2024)

----

- Modified the simple RAG system with Llama2 to support multiple documents (18.11.2024)
- Added document preprocessing when chunks are created. (18.11.2024)

----

- Tables are removed from generated text, preprocessing is improved. (19.11.2024)
- Pictures are extracted from pdfs, small unnecessary pictures are eliminated. (19.11.2024)
- LLaVa model is added to generate summaries of pictures. Then they are embedded with sentence_transformers. Added to vector store (19.11.2024)
- Cleaning vector store bug fixed (force drop table, recreate it) (20.11.2024)

----

- Testing DeepEval with custom LLM (Llama3). For this, I asked for access for Llama3: https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct
Got the access. (20.11.2024)
- Fixed Llama3 access issue for local development environment. 

----

- Created test QA using GPT4o. Context is given to the model and asked to create random QA pairs, then they were compared with our results and added to the report. (10.12.2024)
- Creating a version with CLIP to compare the results (11.12.2024) Because of context window, it is not effective.
- Created basic evaluation with semantic similarity using sentence embedding model and evaluated the answer quality.

**Todo**

- For Llama3, we may need to switch to collab or aws.
- Change to Llama3 once we get access.
- Add basic evaluation
- Create question answer pairs for evaluation.