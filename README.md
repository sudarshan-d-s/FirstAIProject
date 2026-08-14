# FirstAIProject

A simple Python project demonstrating how to use the OpenAI Python SDK to make a chat completion request using an API key loaded from a `.env` file.

## Features

* Uses the official OpenAI Python SDK
* Loads API credentials securely using `python-dotenv`
* Sends a simple chat completion request
* Demonstrates basic prompt structure with system and user messages

## Project Structure

```text
FirstAIProject/
├── openaidemo.py
├── .env              # Not committed to Git
├── .gitignore
├── requirements.txt
└── README.md
```

## Prerequisites

* Python 3.10+
* An OpenAI-compatible API key (e.g. OpenAI or OpenRouter)

## Installation

Clone the repository:

```bash
git clone https://github.com/<your-username>/FirstAIProject.git
cd FirstAIProject
```

Create and activate a virtual environment (recommended):

```bash
python -m venv .venv
```

**Windows**

```bash
.venv\Scripts\activate
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

Install the required packages:

```bash
pip install openai python-dotenv
```

Alternatively, if you have a `requirements.txt` file:

```bash
pip install -r requirements.txt
```

## Configuration

Create a `.env` file in the project root.

Example:

```env
OPENAI_API_KEY=your_api_key_here
```

If you're using OpenRouter instead of OpenAI, you can configure the client with the appropriate base URL in your code.

## Running the Project

Execute the script:

```bash
python openaidemo.py
```

Example output:

```text
Visit Cubbon Park early in the morning for a peaceful walk and enjoy breakfast at one of the nearby cafés.
```

## Technologies Used

* Python
* OpenAI Python SDK
* python-dotenv

## Learning Objectives

This project demonstrates:

* Initializing the OpenAI client
* Managing API keys securely with environment variables
* Sending chat completion requests
* Working with system and user prompts
* Reading responses from the API

## Future Improvements

* Support command-line prompts
* Stream model responses
* Add conversation history
* Compare responses from multiple models
* Handle API errors gracefully
* Add logging and configuration management

## License

This project is intended for learning and experimentation.
