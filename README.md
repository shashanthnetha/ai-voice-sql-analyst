# 🤖 AI Voice-to-SQL Telegram Assistant

A self-hosted AI-powered Telegram bot that converts voice commands into SQL queries and executes them safely using a confirmation guard system.

---

## 📌 Overview

This project is a production-style backend automation system that allows users to:

- Send **voice messages** to a Telegram bot  
- Automatically transcribe audio to text  
- Convert natural language into SQL queries using Google Gemini  
- Safely execute SQL queries on a MySQL database  
- Prevent destructive operations through an explicit confirmation protocol  

The system integrates AI, workflow automation, database execution, and security control into a single architecture.

---

## 🎯 What This Project Can Do

### 1️⃣ Voice-to-Text Conversion
Users send voice messages like:

> “How many users signed up last month?”

The bot:
- Downloads the audio file
- Converts audio to Base64
- Sends it to Gemini for transcription
- Extracts clean text output

---

### 2️⃣ Natural Language → SQL Conversion

The transcribed text is sent to Gemini with a structured prompt including:

- Database name  
- Table name  
- Column structure  
- Execution rules  

Example:

Voice:
> “Show all users created in February”

Generated SQL:
```sql
SELECT * FROM users WHERE MONTH(created_at) = 2;
