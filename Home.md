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

**Todo**
- Add image support. Our images consist of flows, and there are not many. Switching to CLIP may cause us to lose precision in textual side. Will try to use Llava to summarize images as text, then embed them with sentence_transformers.