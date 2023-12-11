## Sentiment Analysis

**Endpoint**: `http://104.131.185.166:3000/analyzeSentiment`

The Logan Language API sentiment analysis feature, also known as opinion mining, is a natural language processing (NLP) technique that involves determining and categorizing the sentiment expressed in a piece of text, such as a review, comment, or social media post. The goal of sentiment analysis is to understand the subjective tone conveyed in the text and classify it as positive, negative, neutral, or mixed.

Passing text into this endpoint is fairly straightforward. A successful call to this endpoint will require an array of objects in JSON format. Each JSON object will need an id, text, and an optional specified language [code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes). An example is shown below:

<img width="1011" alt="Screenshot 2023-12-10 at 9 28 13 PM" src="https://github.com/dhasty1/Logan_Language_API/assets/112661384/b70c9fd2-9bfa-4e79-900a-2d3085d99897">

The API will use the power of Microsoft's Azure AI Language tool to determine the sentiment of the text and will return its findings in the following format:

```JSON
[
  {
    "id": "1",
    "text": "The new Mexican restaurant in town, named El Azure, was a disappointment. The food was unseasoned and the service left a lot to be desired. I may try it again in the future, but will definitely give them time to improve.",
    "overallSentiment": "mixed",
    "confidenceScores": {
      "positive": 0.27,
      "neutral": 0.06,
      "negative": 0.67
    },
    "sentences": [
      {
        "sentenceSentiment": "negative",
        "confidenceScores": {
          "positive": 0,
          "neutral": 0.01,
          "negative": 0.99
        },
        "minedOpinions": [
          {
            "targetText": "Mexican restaurant",
            "targetSentiment": "negative",
            "targetConfidenceScores": {
              "positive": 0.01,
              "negative": 0.99
            },
            "targetAssessments": [
              {
                "text": "disappointment",
                "sentiment": "negative"
              }
            ]
          },
          {
            "targetText": "El Azure",
            "targetSentiment": "negative",
            "targetConfidenceScores": {
              "positive": 0.01,
              "negative": 0.99
            },
            "targetAssessments": [
              {
                "text": "disappointment",
                "sentiment": "negative"
              }
            ]
          }
        ]
      },
      {
        "sentenceSentiment": "negative",
        "confidenceScores": {
          "positive": 0,
          "neutral": 0.02,
          "negative": 0.97
        },
        "minedOpinions": [
          {
            "targetText": "food",
            "targetSentiment": "positive",
            "targetConfidenceScores": {
              "positive": 0.71,
              "negative": 0.29
            },
            "targetAssessments": [
              {
                "text": "unseasoned",
                "sentiment": "positive"
              }
            ]
          }
        ]
      },
      {
        "sentenceSentiment": "positive",
        "confidenceScores": {
          "positive": 0.81,
          "neutral": 0.15,
          "negative": 0.03
        },
        "minedOpinions": []
      }
    ]
  }
]
```

## Named Entity Recognition (NER)

**Endpoint**: `http://104.131.185.166:3000/recognizeNamedEntity`

The Logan Language API Named Entity Recognition (NER) feature is a natural language processing (NLP) technique that focuses on identifying and classifying entities, such as names of people, organizations, locations, dates, and other specific types of entities, within a given text. The primary objective of NER is to extract structured information from unstructured text data by recognizing and categorizing these entities.

Passing text into this endpoint is fairly straightforward. A successful call to this endpoint will require an array of objects in JSON format. Each JSON object will need an id, text, and an optional specified language [code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes). An example is shown below:

<img width="643" alt="Screenshot 2023-12-10 at 9 38 59 PM" src="https://github.com/dhasty1/Logan_Language_API/assets/112661384/bb3ba2c3-1c00-49ec-b4a7-40449c264db8">

The API will use the power of Microsoft's Azure AI Language tool to determine any named entities within the text and will return its findings in the following format:

<img width="632" alt="Screenshot 2023-12-10 at 9 39 14 PM" src="https://github.com/dhasty1/Logan_Language_API/assets/112661384/0a301be0-4ddc-4cc2-829a-6fe26be8d44e">

## Language Detection

**Endpoint**: `http://104.131.185.166:3000/detectLanguage`

The Logan Language API Language Detection feature is a natural language processing (NLP) technique that involves automatically identifying and determining the language of a given piece of text. The primary goal of language detection is to ascertain the language in which the text is written, allowing systems to adapt and respond appropriately based on the identified language.

Passing text into this endpoint is fairly straightforward. A successful call to this endpoint will require an array of objects in JSON format. Each JSON object will need an id and text. An example is shown below:

<img width="536" alt="Screenshot 2023-12-10 at 9 43 53 PM" src="https://github.com/dhasty1/Logan_Language_API/assets/112661384/580bebf1-0839-4cca-8c28-8cbb4d47fc31">

The API will use the power of Microsoft's Azure AI Language tool to determine any named entities within the text and will return its findings in the following format:

<img width="545" alt="Screenshot 2023-12-10 at 9 44 08 PM" src="https://github.com/dhasty1/Logan_Language_API/assets/112661384/c5d3cec6-44a4-4c7a-91ec-71ec33e27a20">

## Please Note

- The structure of the objects being sent must match exactly to the examples shown above or a `400: Bad Request` error will be returned. 
- This is an AI-powered service. Results are usually correct and impressive in nature, but there will be mishaps here and there as this is an emerging technology.