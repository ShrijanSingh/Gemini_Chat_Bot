# GEMINIAI-CHAT-BOT

## Overview
GEMINIAI-CHAT-BOT is a Streamlit-based chatbot powered by Google Gemini Pro. It allows users to ask questions and receive answers in a conversational interface.

## Features
- Streamlit web interface for chat
- Google Gemini Pro integration
- Chat history display
- Styled chat messages

## Setup Instructions
1. Clone this repository.
2. Install required Python packages:
   - `streamlit`
   - `google-generativeai`
   - `python-dotenv`
3. Create a `.env` file in the project root and add your Google API key:
   ```env
   GOOGLE_API_KEY=your_api_key_here
   ```
4. Run the app:
   ```powershell
   streamlit run app1.py
   ```

## Usage
1. Open the app in your browser (Streamlit will provide a local URL).
2. Enter your question in the input box and click "Ask the question".
3. View the conversation history below the input.

## File Structure
- `app1.py`: Main Streamlit app
- `requirements.txt`: List of dependencies
- `.env`: Environment variables (not included)

## License
MIT