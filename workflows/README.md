# Workflows

## Import Order

**Important:** Import `ai_note_structurer_v1` first, then `telegram_ingest_v1`.  
The ingest workflow calls the structurer by workflow ID — you need the structurer to exist first.

## telegram_ingest_v1.json

**Trigger:** Telegram message with a document attachment

**What it does:**
1. Checks if the file is a PDF → saves to `files/ingest/pdf/`
2. If not PDF, checks if it's TXT → saves to `files/ingest/txt/`
3. If neither, replies with an error message
4. Calls `ai_note_structurer_v1` with the file path and type
5. Merges the result with the original chat ID
6. Sends formatted notes back to the user

**After importing:** Update the **"Call ai_note_structurer_v1"** node with the workflow ID of the structurer workflow (found in the n8n URL when you open that workflow).

## ai_note_structurer_v1.json

**Trigger:** Called by another workflow (not directly triggered)

**What it does:**
1. Routes based on file type (PDF or TXT)
2. For PDF: reads file from disk → extracts text via PDF extractor
3. For TXT: reads file from disk → normalizes text
4. Sends text to local Ollama LLM with a structured prompt
5. Parses the JSON response
6. Validates the schema
7. Returns structured notes object with `title`, `key_points`, `concepts`, `review_questions`

**LLM endpoint:** `http://host.docker.internal:11434/api/generate`  
Edit the `llm_structuring_engine` node to change model or endpoint.