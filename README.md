# CS417 Semester Project - Group 10
## RAG on Climate and Weather Documents

**Group members:** Zoha Areaj, Iqra Khan, Laiba Asim
**Instructor:** Dr. Zirak Khan (Fall 2026)

### About the project
We made a small Retrieval-Augmented Generation (RAG) system. It searches public climate documents of Pakistan and answers questions using a small language model. It is also the information part of our FYP, a climate risk platform for heatwave and drought in Balochistan.

- **Paper implemented:** Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al., NeurIPS 2020)
- **Paper presented:** Lost in the Middle: How Language Models Use Long Contexts (Liu et al., TACL 2024)

### Documents used
| Document | Source |
|---|---|
| NDMA Heatwave Advisory (April 2025) | National Disaster Management Authority |
| State of the Climate in Asia 2024 | World Meteorological Organization |
| Balochistan Drought Needs Assessment (2019) | IOM / Natural Disasters Consortium |
| Pakistan Monthly Climate Summaries (Jul 2024, Sep 2024, Feb 2025) | Pakistan Meteorological Department (via NOAA NCEI) |

In total there are 6 PDFs, 141 pages and 373 chunks.

### What the notebook does
1. Downloads the PDFs into Google Drive.
2. Reads and cleans the text page by page.
3. Splits the text into chunks of 150 words with a 30-word overlap.
4. Retrieves relevant chunks in two ways:
   - TF-IDF (keyword matching)
   - all-MiniLM-L6-v2 embeddings with FAISS (meaning-based search)
5. Answers questions with Qwen2.5-1.5B-Instruct, with RAG and without RAG.
6. Evaluates retrieval and answer accuracy on 30 reference questions.
7. Ablations: chunk size (100, 150, 250 words) and number of passages (top-k 1, 3, 5).
8. Lost in the Middle test: moves the correct passage to positions 1, 3, 5, 7 and 10 out of 10 passages.
9. Error analysis: manual check of all answers, retrieval failures vs generation failures.
10. Bug diary of the problems we fixed.
11. Gradio demo that shows the answer with and without RAG, and the source passages used.

### Main results (30 questions)
| Setting | Top-3 retrieval | Answer accuracy (automatic) | Answer accuracy (manual) |
|---|---|---|---|
| Without RAG | - | 10.0% | 10.0% |
| RAG + TF-IDF | 81.5% | 66.7% | 73.3% |
| RAG + Embeddings | 51.9% | 53.3% | 53.3% |

TF-IDF works better on our documents because they are full of exact numbers, dates and place names. On questions that use the same words as the document, TF-IDF found the correct chunk in 90% of cases and embeddings in 30%. On paraphrased questions the gap was smaller (76.5% vs 64.7%).

### How to run
1. Open `CS417_G10_RAG_Climate.ipynb` in Google Colab.
2. Go to Runtime > Change runtime type and select T4 GPU.
3. Click Runtime > Run all and allow Google Drive access.
4. `questions.csv` and `answer_results_manual.csv` are downloaded from this repository automatically.
5. The Gradio demo opens at the end of the notebook with a public link.

Files are saved in `MyDrive/CS417_G10_RAG/`. If a PDF does not download, upload it by hand to `MyDrive/CS417_G10_RAG/docs/`.

### Files in this repository
| File | What it is |
|---|---|
| `CS417_G10_RAG_Climate.ipynb` | main notebook |
| `questions.csv` | 30 test questions with answers |
| `answer_results_manual.csv` | all 90 answers checked by hand, with error notes |
| `requirements.txt` | Python libraries |
| `README.md` | this file |

### References
1. Lewis et al. (2020). Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks. https://arxiv.org/abs/2005.11401
2. Liu et al. (2024). Lost in the Middle: How Language Models Use Long Contexts. https://arxiv.org/abs/2307.03172
3. Sentence-Transformers: all-MiniLM-L6-v2
4. FAISS (Facebook AI Similarity Search)
5. Qwen2.5-1.5B-Instruct (Hugging Face)

### AI tools used
We used Claude (AI assistant) for help with the code structure and debugging. All group members ran and understood the code.
