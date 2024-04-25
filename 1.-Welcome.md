
# Welcome to the PACPals wiki!

<img src="https://github.com/calebleehy/gxs-sentiment-analysis/assets/156599563/7ad6fc5b-6d80-4829-9a81-289f930cd28f" width="300" height="300"> 

In the current era of digital banking, where convenience meets technology, customer feedback has become the cornerstone for enhancing service quality and operational efficiency. GXS Bank, a digital bank in Singapore, is at the forefront of this revolution, emphasising customer satisfaction and continuous improvement. As banking services shift from traditional brick-and-mortar branches to smartphones and computers, understanding customer sentiments through their reviews is more crucial than ever.

Think of sentiment analysis as a digital analyst that sifts through text, identifying emotions and opinions expressed by customers. This system not only processes whether the sentiments are positive, negative, or neutral but also delves deeper to understand the context and nuances of customer feedback.

## What is our project about?
Our project is Sentiment Analysis with Large Language Models (LLMs) on customer reviews of GXS Bank. The goal of our project is to improve service quality of GXS bank, achieved through enhanced customer understanding and data-driven decision-making.

## Who is GXS?
GXS Bank is a digital bank in Singapore backed by a consortium consisting of Grab Holdings Inc. - Southeast Asia’s leading super app, and Singtel - Asia’s leading communications technology group.

<img src="https://www.ft.com/__origami/service/image/v2/images/raw/https%3A%2F%2Fcms-image-bucket-production-ap-northeast-1-a7d2.s3.ap-northeast-1.amazonaws.com%2Fimages%2F0%2F1%2F2%2F2%2F42022210-1-eng-GB%2F20220831+Grab+Singtel+GXS+digital+bank+app.jpg?width=700&fit=cover&gravity=faces&dpr=2&quality=medium&source=nar-cms" width="700"> 

## What is sentiment analysis?
Sentiment analysis for customer reviews of a bank refers to the computational process of identifying and categorising opinions expressed in the reviews to determine whether the customer's attitude towards the bank's services and products is positive, negative, or neutral.

![sentiment-analysis](https://github.com/calebleehy/gxs-sentiment-analysis/assets/156599563/dc6f06aa-f0eb-4f6d-b47f-8de562d87174)

## How do LLMs work?
Firstly, the input text is broken down into tokens. These tokens are converted into an initial vector representation called embeddings. They then go through transformer layers which use attention mechanisms to weigh the importance of different words in relation to each other. This is crucial for understanding the overall sentiment of a sentence. All these layers would result in the final hidden state of the LLM, which is a vector that represents the entire input review, containing both the contextual and semantic information necessary for further tasks. The output is produced by mapping the final hidden states to a label.

![LLM](https://github.com/calebleehy/gxs-sentiment-analysis/assets/156599563/d9c9b6f1-1f98-4f8c-ab23-79fc4e985a30)