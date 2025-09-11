# MentalHealth-Chatbot

#Overview

The MentalHealth-Chatbot is an AI-driven application designed to provide conversational support for individuals seeking assistance with mental health concerns. Built using Python, FastAPI, and OpenAI's GPT-3.5-turbo, this chatbot offers empathetic responses and resources for users in need.

#Features
Conversational Interface: Engage in real-time chats with the AI to discuss mental health topics.
Crisis Detection: Identifies urgent situations and provides appropriate responses.
Chat Logging: Records conversations in a CSV file for future reference.
Multilingual Support: Capable of understanding and responding in multiple languages.

#Installation
#Prerequisites

Ensure you have the following installed:
Python 3.8 or higher
Anaconda (for managing environments)

#Setup Steps
Clone the Repository:
git clone https://github.com/gaurifying/MentalHealth-Chatbot.git
cd MentalHealth-Chatbot

#Create and Activate the Conda Environment:

conda create -n mental_health_chatbot python=3.8
conda activate mental_health_chatbot


#Install Dependencies:
pip install -r requirements.txt
Set Up OpenAI API Key:
Obtain your API key from OpenAI 
and set it as an environment variable:
export OPENAI_API_KEY="your-api-key-here"

On Windows, use:
set OPENAI_API_KEY=your-api-key-here

#Usage

To start the chatbot server:
uvicorn main:app --host 127.0.0.1 --port 8000 --reload

Access the chatbot interface by navigating to http://127.0.0.1:8000 in your web browser.

#File Structure

*main.py*: Entry point for the FastAPI application.

*chat_engine.py*: Handles the logic for generating AI responses.

*crisis.py*: Contains functions to detect crisis situations.

*doc_engine.py*: Manages document retrieval for resource suggestions.

*logger.py*: Logs chat interactions to a CSV file.

*models.py*: Defines data models for chat sessions.

*requirements.txt*: Lists all necessary Python packages.

*chatbot-ui/*: Frontend interface for user interactions.

*data/*: Stores any necessary data files.

#Acknowledgments

OpenAI: For providing the GPT-3.5-turbo model.
FastAPI: For the web framework.
Anaconda: For environment management.
