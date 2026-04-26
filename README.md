# TOPSIS for Pretrained Models

## Assignment

Apply TOPSIS to find the best pretrained model for Text Sentence Similarity.

Roll Number: 102316103  
Task: Text Sentence Similarity

## Models Compared

1. sentence-transformers/all-MiniLM-L6-v2
2. sentence-transformers/all-MiniLM-L12-v2
3. sentence-transformers/paraphrase-MiniLM-L6-v2
4. sentence-transformers/paraphrase-mpnet-base-v2
5. sentence-transformers/all-mpnet-base-v2

## Evaluation Metrics

| Metric | Impact |
|---|---|
| Spearman Correlation | Positive |
| Pearson Correlation | Positive |
| Inference Time | Negative |
| Model Size | Negative |

## Methodology

1. Loaded the STS Benchmark dataset.
2. Generated sentence embeddings using pretrained sentence-transformer models.
3. Calculated cosine similarity between sentence pairs.
4. Compared predicted similarity with actual similarity scores.
5. Applied TOPSIS using weighted normalized decision matrix.
6. Ranked the models based on TOPSIS score.

## Results

The final ranked results are available in:

`topsis_sentence_similarity_results.csv`

## Graph

![TOPSIS Score Graph](topsis_score_graph.png)

## Conclusion

Based on the TOPSIS analysis, the best pretrained model is the model with the highest TOPSIS score in the results file.
