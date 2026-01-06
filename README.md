# RAG-chatbot

## Proof of Concept
A knowledge chatbot using Retrieval Augmented Generation (RAG) techniques. This system adds 3rd-party information to an LLM, has memory, and experiments with advanced RAG techniques. A simple chat UI allows question and answering.

### Architecture
- RAG system built on **LangChain** (agents), **LlamaIndex** (retrieval), **pgvector** (vector store), **OpenAI** (embeddings & LLM).  
- **Django** backend.  
- Simple chat frontend using HTML, Bootstrap, and JavaScript.

### Features
- **Agentic behavior**: Decides autonomously which tools or sources to use to answer user queries.  
- **Memory**: Tracks conversation context with a rolling window of six messages.

### Advanced RAG Techniques Tested
- **Small-to-large retrieval**: Embed in small chunks, feed context to LLM with expanded window.  
- **Recursive retrieval**: Chooses between semantic search or summarization tasks.  
- **Subquery engine**: Breaks user queries into sub-questions for targeted answers.  
- **Graph-based retrieval**: Experimenting with Neo4J for knowledge graph queries.
