Smart College FAQ Assistant

Project Overview

The Smart College FAQ Assistant is an AI-powered chatbot developed using Retrieval-Augmented Generation (RAG).

It retrieves relevant information from a PDF knowledge base and generates answers using Google Gemini AI.

Objectives

- Provide quick answers to college-related questions.
- Retrieve information from PDF documents.
- Generate context-based answers.
- Handle questions when information is unavailable.

Technologies Used

- Python
- Google Colab
- Sentence Transformers
- NumPy
- PyMuPDF
- Google Gemini API
- Gradio

Workflow

1. Upload the FAQ PDF.
2. Extract text using PyMuPDF.
3. Split the text into chunks.
4. Generate embeddings using Sentence Transformers.
5. Retrieve relevant chunks using cosine similarity.
6. Generate answers using Gemini AI.
7. Display answers through Gradio.

Key Features

- PDF-based question answering.
- Semantic search.
- AI-generated responses.
- Source page references.
- Unsupported question handling.
- Interactive chatbot interface.

Testing

The chatbot was tested with:

- College working hours.
- Attendance requirements.
- Leave procedures.
- Library timings.
- Unsupported questions.

Future Enhancements

- Multiple PDF support.
- ChromaDB integration.
- Improved chatbot interface.
- Real-world college deployment.

Author

Melvin Sheeja D.

Note: The current PDF contains illustrative sample college information, not verified official college policies.
