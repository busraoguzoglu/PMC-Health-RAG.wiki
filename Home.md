Welcome to the PMC-Health-RAG wiki!

# Notes on Development

[PostgreSQL Pgvector Usage](https://github.com/busraoguzoglu/PMC-Health-RAG/wiki/PostgreSQL-Pgvector-Usage)

# Project Plan

**Done**
- Run the RAG code to test the demo. (21.10.2024)
- Gathered 5 articles as a starting point from PMC Public Access (13.11.2024)
- Modified the simple RAG system with Llama2 to support multiple documents (18.11.2024)
- Added document preprocessing when chunks are created. (18.11.2024)

**Todo**
- Delete and create new table does not seem to work. It shows results with older text chunks still. We need to fix this as the next step.
- Processed documents include tables. Remove tables from text.
- Add image support.