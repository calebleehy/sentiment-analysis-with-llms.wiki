## What is Mistral 7b?

Mistral 7b is a freely accessible model available under the Apache 2.0 license. It is designed for rapid inference and handling longer sequences utilizing grouped-query and sliding-window attention to optimise for faster inference and lower cost (Mistral AI, 2023).
Mistral 7b is a 7.3 billion parameter language model that has outperformed other models like the 13 billion parameter Llama 2 model on all tasks and the 34 billion parameter Llama 1 on many benchmarks (Mistral AI, 2023). It can be also fine-tuned for specific use cases such as sentiment analysis of bank reviews in our project.

## How will we use this model?
1. Data Scraping and Preparation

    This phase involves scraping all customer feedback data of GXS and its competitors from Google Play and Apple App Store reviews, together with comprehensive data preprocessing for syntax.

2. Prompt engineering

    Prompt engineering involves crafting precise instructions to guide the output of Mistral 7b toward desired content or behaviours which is necessary in our project in order to provide the client with what they want. We will see this in action in the next few steps.\
The steps are as follows:
    * Prompt Mistral 7b to put itself in the shoes of a member of the customer service team
    * Set the context by giving Mistral 7b a general outlook of our requirement
    * Feed Mistral 7b with the specific instructions for the output we desire

3. Topic modelling

    Topic modeling involves determining the “topic”, or category of the reviews.
    * Task: Get Mistral 7b to perform classification of the reviews with the categories we provide
    * Service: Classify to a service category, app, or banking
    * Issue: Classify to a list of set-specific issues

    <img width="524" alt="image" src="https://github.com/calebleehy/gxs-sentiment-analysis/assets/76025287/6d5c6729-7ceb-41a2-8f1c-26c864f3e67d">\
    <img width="523" alt="image" src="https://github.com/calebleehy/gxs-sentiment-analysis/assets/76025287/bf831069-d85b-48b4-9129-a708c6a1e90d">

4. Sentiment Analysis
    We will use the model to give us an overall sentiment of the review - Positive, Negative or Neutral
    
    <img width="526" alt="image" src="https://github.com/calebleehy/gxs-sentiment-analysis/assets/76025287/a114cfa0-3959-4bfc-adb9-e14f3169bfbe">

5. Develop Recommendation System
   
    Recommendation: A specific recommendation the client can consider for each issue

    Task: Prompt Mistral 7b for a recommendation based on the classification
    
    <img width="521" alt="image" src="https://github.com/calebleehy/gxs-sentiment-analysis/assets/76025287/217a4e13-16bf-462b-af52-5a04ee038788">\
    <img width="402" alt="image" src="https://github.com/calebleehy/gxs-sentiment-analysis/assets/76025287/51b41372-bb10-47ce-8e3f-24a05b92fa81">

## Evaluation of Mistral 7b

We will benchmark Mistral 7b with Robustly Optimised BERT-pretrained (RoBERTa) base model
* According to the TweetEval benchmark published in 2020, RoBERTa achieved an accuracy of 71.3% in sentiment analysis on Twitter text data (Barbieri et al., 2020).

* Performing Sentiment analysis on our scraped data using RoBERTa:
Mistral classifies slightly fewer reviews as positive, significantly more as neutral, and substantially fewer as negative

    <img width="468" alt="image" src="https://github.com/calebleehy/gxs-sentiment-analysis/assets/76025287/84ea5e43-176f-4f5c-8604-1f552a8f4b40">

* Mistral tends to classify more 1 and 5-star reviews as neutral, while RoBERTa accurately labeled more 1-star reviews as negative and 5-star reviews as positive. We observe that Mistral shows less certainty in classification.

    <img width="468" alt="image" src="https://github.com/calebleehy/gxs-sentiment-analysis/assets/76025287/b1f661d7-5d1f-496e-a03e-387f3b56d546">

    The limitations of Mistral can be seen, especially in recognizing context, sarcasm, and vague reviews.

## Alternatives to our model
We will now explore alternatives that can be applied to perform sentiment analysis on GXS customer reviews.

<img width="468" alt="image" src="https://github.com/calebleehy/gxs-sentiment-analysis/assets/76025287/4705dcbc-fdf0-4c21-82fe-9729802a594f">
(Wankhade et al., 2022) 

## Lexicon based methods

Example: VADER

Lexicons are the collection of tokens where each token is assigned with a predefined score which indicates the neutral, positive and negative nature of the text. In a Lexicon Based Approach, for a given review or text, the aggregation of scores of each token is performed, i.e., positive, negative, neutral scores, and are then summed separately. In the final stage, overall polarity is assigned to the text based on the highest value of individual scores (Wankhade et al., 2022). 

Pros:

* No training data is required
* Computationally efficient

Cons:
    
* Domain Dependance: A positive word in one domain may be negative in another. These models generally perform well only within the narrow domain for which they were specifically crafted. It is not likely to perform well on unseen data.
* These methods usually do not identify sarcasm, negation, grammar mistakes, misspellings, or irony (Dilmegani, 2024). This is a crucial limitation in our sentiment analysis project.













