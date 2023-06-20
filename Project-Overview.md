Welcome to the Project Overview page of OpenDTS. Here, you will find detailed information about what OpenDTS is, its objectives, and why it's an important tool in today's digital age.

## What is OpenDTS?

OpenDTS, or Domestic Threat Scanner, is a Python-based application designed to monitor and analyze social media streams, particularly Twitter, for potential domestic terrorism threats. By using advanced techniques such as sentiment analysis and anomaly detection, OpenDTS aims to identify online posts that indicate an intention to commit mass harm.

## Objectives

The primary objectives of OpenDTS are:

- **Real-time Monitoring**: To continuously monitor social media streams for potential threats.
- **Data Analysis**: To analyze the sentiment and content of social media posts using machine learning models.
- **Threat Identification**: To identify posts that indicate a potential threat based on certain criteria.
- **Data Visualization**: To provide a visual representation of the identified threats, making it easier for users to understand the data.
- **Community Safety**: To provide communities with early warnings about potential violence, helping them prepare and protect themselves.

## How Does OpenDTS Work?

OpenDTS collects data from various sources, with a focus on real-time Twitter data. It then prepares this data for analysis by cleaning and organizing it. Leveraging the power of machine learning models, OpenDTS performs sentiment analysis on the collected data and compares the results with a unique vector database. If the content of a post is found to have a high similarity to known extremist content, it is flagged as a potential threat.

## Why is OpenDTS Important?

In the modern world, social media platforms are often used to spread information rapidly. While this has many benefits, it can also be used maliciously to spread harmful content or coordinate acts of violence. OpenDTS serves as a tool for identifying such content in real-time, allowing for quicker responses and potentially preventing acts of violence.

## Technologies Used

OpenDTS utilizes various libraries and services to achieve its functionality:

- **Python**: The primary programming language used for developing OpenDTS.
- **OpenAI**: Used for generating embeddings and performing sentiment analysis.
- **Pinecone**: A vector database service used for storing and querying similar tweets based on embeddings.
- **Tweepy**: A Python library for accessing the Twitter API.

## Legal and Ethical Considerations

Given the sensitive nature of the data being processed, OpenDTS is designed with privacy and legal compliance in mind. All personally identifiable information is redacted from the data before processing, and the application complies with relevant data privacy laws.

## Next Steps

- Learn about the [Roadmap](Roadmap) of OpenDTS.
- Get started with setting up and running OpenDTS in the [Getting Started](Getting-Started) guide.
