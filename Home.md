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

**Todo**
- There is a bug. When we add embeddings to vector store number of embeddings in store always go up. This should not happen. This shows we are not able to clean the vector store.