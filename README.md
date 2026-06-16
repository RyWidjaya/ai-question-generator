# AI Question Generator

A LangChain application that automatically generates detailed beginner-level questions and step-by-step solutions on any topic using Google Gemini.

## What it does

1. Takes a topic as user input
2. Generates a detailed, multi-part beginner-level question on that topic
3. Feeds the question into a second chain that generates a full step-by-step solution
4. Returns both the question and answer

## Tech Stack

- **Python**
- **LangChain** — sequential chain orchestration
- **Google Gemini 3.5 Flash** — LLM for question and answer generation
- **python-dotenv** — secure API key management

## Setup

### 1. Clone the repository
```bash
git clone https://github.com/RyWidjaya/ai-question-generator.git
cd ai-question-generator
```

### 2. Install dependencies
```bash
pip install langchain-google-genai langchain-core python-dotenv
```

### 3. Create a `.env` file
Create a file called `.env` in the root of the project and add your Gemini API key:
```
GEMINI_TOKEN=your_gemini_api_key_here
```
You can get a free API key at [aistudio.google.com](https://aistudio.google.com)

### 4. Run the application
```bash
python AI_Quiz.ipynb
```
When prompted, enter any topic and the application will generate a question and solution.

## Example Output

**Input:** `Mathematics`

**Output:**
- A detailed multi-part beginner-level mathematics question
- A full step-by-step solution covering every aspect of the question

## Project Structure

```
ai-question-generator/
├── AI_Quiz.ipynb       # Main application
├── .env                # API key (not tracked by Git)
├── .gitignore          # Excludes .env from version control
└── README.md           # Project documentation
```

## Security

API keys are stored in a `.env` file which is excluded from version control via `.gitignore`. Never hardcode API keys directly in your code.

## Author

Ryan Widjaya — First Year Computer Science Student, University of Western Australia  
Self-studying AI Engineering and LangChain as part of a personal development path toward Full Stack AI Engineering.
