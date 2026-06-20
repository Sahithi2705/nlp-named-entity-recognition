# nlp-named-entity-recognition
Named Entity Recognition (NER) is a Natural Language Processing technique that identifies and classifies named entities such as people, organizations, locations, dates, and monetary values in text. It helps extract structured information from unstructured data.
# NLP Named Entity Recognition (NER) using spaCy

## Overview

Named Entity Recognition (NER) is a Natural Language Processing (NLP) technique that identifies and classifies named entities in text into predefined categories such as Person, Organization, Location, Date, Time, Money, and more. It transforms unstructured text into structured information, making it useful for various NLP applications.

## Objective

To implement Named Entity Recognition using Python and the spaCy library to identify and classify named entities from a given text.

## Tools and Libraries

* Python
* spaCy
* Pandas
* Google Colab

## Dataset

A sample paragraph containing names of people, organizations, locations, and dates is used to demonstrate the NER process.

## Implementation Steps

1. Install and import the required libraries.
2. Download and load the spaCy English language model.
3. Input a sample paragraph.
4. Process the text using the spaCy NLP pipeline.
5. Extract named entities and their labels.
6. Display the extracted entities in tabular format.
7. Visualize the entities using spaCy's `displacy` module.

## Sample Output

| Entity        | Label  |
| ------------- | ------ |
| Sundar Pichai | PERSON |
| Google        | ORG    |
| Chennai       | GPE    |
| India         | GPE    |
| California    | GPE    |
| 1998          | DATE   |

## Common Entity Labels

| Label   | Description                   |
| ------- | ----------------------------- |
| PERSON  | Names of people               |
| ORG     | Organizations or companies    |
| GPE     | Countries, cities, and states |
| LOC     | Non-political locations       |
| DATE    | Dates or periods              |
| TIME    | Specific times                |
| MONEY   | Monetary values               |
| PERCENT | Percentages                   |
| PRODUCT | Products or services          |
| EVENT   | Named events                  |

## Applications

* Information Extraction
* Resume Parsing
* News Analysis
* Search Engines
* Chatbots
* Question Answering Systems
* Healthcare and Financial Text Analysis

## Conclusion

Named Entity Recognition was successfully implemented using the spaCy library. The model accurately identified and classified named entities from the input text, demonstrating how NER converts unstructured text into structured information for real-world NLP applications.
