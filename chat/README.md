# Language Learning Assistant

A Streamlit-based language learning assistant that helps users practice conversations in different languages.

## Features

- Multi-language support (Hebrew, English, Arabic, Russian, Spanish, French, German)
- Different proficiency levels (Beginner, Intermediate, Advanced)
- Various topics (General Conversation, Business, Travel, Food, Technology, Culture, Grammar, Vocabulary)
- Interactive chat interface

## Installation

1. Clone this repository
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Run the application:
   ```
   streamlit run languuage/frontend.py
   ```

## Files

- `languuage/frontend.py` - Main Streamlit interface
- `languuage/backend.py` - Backend logic for LLM calls
- `requirements.txt` - Python dependencies
- `language_assistant_prompt.txt` - System prompts