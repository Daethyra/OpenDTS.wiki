# Getting Started

Welcome to the Getting Started guide for OpenDTS. This page will walk you through the prerequisites, installation, configuration, and initial setup to get OpenDTS up and running.

## Prerequisites

Before you begin, make sure you have the following:

- Python 3.10 or higher
- A Twitter Developer Account and API keys
- OpenAI API key
- Pinecone API key
- Git (for cloning the repository)

## Installation Guide

Follow these steps to install OpenDTS:

1. **Clone the Repository**:
   ```
   git clone https://github.com/Daethyra/OpenDTS.git
   ```
   
2. **Navigate to the OpenDTS Directory**:
   ```
   cd OpenDTS
   ```

3. **Install the Required Libraries**:
   ```
   pip install -r requirements.txt
   ```

4. **Set Up Environment Variables**:
   - Create a `.env` file in the root directory.
   - Add your Twitter API keys, OpenAI API key, and Pinecone API key to the `.env` file.

5. **Run OpenDTS**:
   ```
   python main.py
   ```

## Configuration

You may need to configure OpenDTS by setting up stream rules for filtering Twitter content. Refer to the [API Documentation](./API-Documentation) for details on how to manage stream rules.

## Next Steps

Once you have OpenDTS up and running, you can start exploring its features. Check out the [Data Visualization](./Data-Visualization) page to learn how to interpret the dynamic heatmap, or head over to the [Roadmap](./Roadmap) to see what's coming next.

[Back to Home](./Home)
