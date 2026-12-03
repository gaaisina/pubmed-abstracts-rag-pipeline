# RAG on PubMed Abstracts about Muscle Hypertrophy
 
A small retrieval-augmented generation (RAG) pipeline that compares a biomedical and a general embedding model.

## How to run
1. Open the notebook in Jupyter or VS Code
2. Make sure the CSV files are in the data folder
3. Run cells from top to bottom

## Models (all from HuggingFace)

| Use | Model |
|---|---|
| Biomedical embeddings | [NeuML/pubmedbert-base-embeddings](https://huggingface.co/NeuML/pubmedbert-base-embeddings) |
| General embeddings | [sentence-transformers/all-mpnet-base-v2](https://huggingface.co/sentence-transformers/all-mpnet-base-v2) |
| Answer generation | [Qwen/Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) |

## Data
 Source - PubMed. Selection of 64 abstracts - based on a query that specifies parameters for abstracts

 ```text
 ("muscle hypertrophy"[Title/Abstract] OR "muscle growth"[Title/Abstract]) AND "resistance training"[Title/Abstract] AND hasabstract[text] AND (randomized controlled trial[Publication Type] OR clinical trial[Publication Type]) AND ("2020"[Date - Publication] : "2025"[Date - Publication]) AND english[Language]
 ```
## Refrences
- PubMed query. https://erilu.github.io/pubmed-abstract-compiler/
- MRR and HitRate@k code. https://medium.com/@rhaldar9/how-to-measure-your-rag-systems-performance-a-guide-1aba135bf476

- General reference, code for the answer generation function https://machinelearningmastery.com/building-a-rag-pipeline-with-llm-embeddings-and-scikit-learn/. 
