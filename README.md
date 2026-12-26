# YouTube Trailer Comment Sentiment

What did viewers think of a film trailer? This notebook reads 189 YouTube comments, scores each one as positive, negative or neutral, and shows the words behind the scores.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KanishkPatel0206/ml-prediction/blob/main/Final_Project_AI_NLP.ipynb)

## Results

| Sentiment | Share of comments |
|---|---|
| Negative | 41.8% |
| Neutral | 34.4% |
| Positive | 23.8% |

![Share of positive, negative and neutral comments](assets/sentiment.png)

![The most common positive and negative words](assets/top_words.png)

## How it works

1. Load the comments from an Excel file.
2. Remove common words such as "the" and "is" with NLTK.
3. Score each comment with VADER, and with a DistilBERT model from Hugging Face.
4. Combine the scores, then draw the charts and word clouds.

## Run it

Open the notebook in Colab with the button above. The comments file is not included, so upload your own Excel file with a column called `Comments` and change the file name in the notebook.

## Known limits

- The sample is small: 189 comments on one trailer.
- The results were not compared with labels made by people, so the accuracy is unknown.
- Removing common words also removes "not", which can flip the meaning of a comment.
- It describes the comments. It does not predict box office success.

## Licence

[MIT](LICENSE)
