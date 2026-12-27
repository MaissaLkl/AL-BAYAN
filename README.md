# AL-BAYAN (البيان): Adaptive Arabic Grammar Learning

A web application that helps learners, especially in underserved regions of Algeria, practise Arabic grammar (i'rab, morphology, diacritization) using fine-tuned language models and Retrieval-Augmented Generation (RAG).

Natural Language Processing course project, ENSIA, Fall 2025.

## Repository Links

### GitHub Repositories
- **Website (Frontend + Backend)**: [Zinebbrk/el-bayan](https://github.com/Zinebbrk/el-bayan)
- **RAG System**: [HamzaAbdelazizDia/Al-BAYAN](https://github.com/HamzaAbdelazizDia/Al-BAYAN)

### Datasets
- **Preprocessed Datasets**: [Google Drive folder](https://drive.google.com/drive/folders/1Yi59y99ok6fBii7EnWhYvKRtWBHpJ0rt?usp=drive_link)

## Features

- Lessons at three levels (beginner, intermediate, advanced) with progressive unlocking
- Grammar chatbot for questions, sentence correction and i'rab
- Quizzes and assessments with feedback
- Mistake tracking to target practice exercises
- Games, XP, badges and streaks

## Approach

| Task | Method |
|---|---|
| Diacritization, morphology, error correction | Sequential fine-tuning with LoRA/QLoRA (Qwen, AceGPT) |
| I'rab analysis and grammar rules | RAG with Gemini 2.0 Flash |

I'rab was moved to RAG because there was too little annotated data to fine-tune it well.

**RAG pipeline:** 512-character chunks (128 overlap), `paraphrase-multilingual-mpnet-base-v2` embeddings, FAISS cosine-similarity search, served through FastAPI with streaming.

## Tech stack

- **Frontend:** React 18, TypeScript, Tailwind CSS
- **Backend and data:** Supabase (PostgreSQL with row-level security), FastAPI
- **ML:** Hugging Face models, QLoRA, FAISS

## Data

PADT (Universal Dependencies), Tashkeela, Quranic morphological annotations, error-correction pairs with generated explanations, i'rab analyses generated from Algerian history texts, and Arabic grammar textbooks.

## Findings and limitations

- AraBERT and AraGPT were unsuitable for instruction-following tasks and hallucinated on test data.
- RAG performed better than fine-tuning for i'rab in our qualitative testing.
- The fine-tuned models remain limited, and the system relies mainly on RAG.
- No user testing with learners has been carried out yet.

## Team

This was a group project in which members experimented with different parts of the system to gain a good understanding and experience of the whole.

**My contributions:**
- Led the error detection dataset work
- Evaluated AraBERT and identified its hallucination problems
- Co-designed the database architecture
- Took part in Qwen fine-tuning experiments
- Contributed to AceGPT model development

**Teammates:** Aymen Seray (team leader), Hamza Abdelaziz Dia, Hanane Boubenider, Sarab Saidane, Zineb Berrekia.

## Acknowledgments

Thanks to Professor Guessoum for guidance and grammar resources.
