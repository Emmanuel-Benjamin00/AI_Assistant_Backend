# AI Assistant: features and how it works

**In one line:** it answers questions only from its own documents and shows where each answer came from.

Live site: https://brave-pond-04cc21b00.4.azurestaticapps.net

The code files are explained in [aiassistant_files_explanation.md](../../../PlanForAIEngineer/MainTopicsLearnAndCode/Day7/Notes/aiassistant_files_explanation.md).

## 1. What is on the screen

**Three ways to answer**

| Button | What it does | Use it for |
|---|---|---|
| **RAG · streaming** | Searches once, then writes the answer word by word | A direct question |
| **Agent · tools** | The AI decides what to search or read, step by step | Summaries and comparisons |
| **LangChain** | Same as RAG, built with the LangChain library | Showing you know both ways |

**Search options** (not for the agent)

| Option | Meaning |
|---|---|
| **Hybrid** | Searches by meaning and by exact words |
| **Vector only** | Searches by meaning only |
| **Top K** | How many text pieces the AI gets: 1 to 10, default 5 |
| **Re-rank with LLM** | The AI sorts the pieces again, best first. Can be more accurate, but slower |

**The rest of the screen**

- **Sample questions:** click one to fill the question box.
- **Answer:** has numbers like `[1]` that point to the sources.
- **Sources:** the exact text used, with document, page (PDF) and scores.
- **Tool calls:** each step the agent took (agent only).
- **Indexed documents:** what it can answer from.
- **Add a document:** PDF, DOCX, TXT or Markdown up to 10 MB, or pasted text. Needs the access key.

## 2. When you add a document

1. The app reads the text. A PDF is read page by page.
2. It cuts the text into pieces (**chunks**) of up to 1,200 characters.
3. OpenAI turns each piece into 1,536 numbers that hold its meaning (**embedding**).
4. The text and numbers are saved in the **Neon** database.

## 3. When you ask a question

Example: "What is an 835?"

1. The question is turned into numbers too.
2. **Meaning search** finds pieces with similar meaning.
3. **Word search** finds pieces with the same words, such as "835".
4. **RRF** joins the two lists. A piece near the top of both comes first.
5. The best 5 pieces and the question go to **gpt-4o-mini**.
6. The AI is told: use only these pieces, or say "I don't know".
7. The answer appears word by word, with its sources.

**The agent is different.** It has 3 tools: search, list documents, read a document. It picks one, looks at the result, then decides the next step. It stops when it has an answer, or after 5 rounds.

## 4. What protects the app

- **Hourly limits per visitor:** 30 questions, 15 agent questions, 10 uploads
- **Retries** if OpenAI is busy
- **Clear error messages** if something fails
- **API keys stay on the server**, never in the browser

## 5. What it can't do (use for "What would you improve?")

- **No memory:** each question is separate, so "tell me more" won't work
- **No login:** everyone sees the same documents
- **No delete button** on the screen
- **No scanned PDFs:** it can't read text inside images

## 6. Try it (10 minutes)

- [ ] **RAG:** ask "What does the CO adjustment group code mean?" Open **Sources** and find `vector #` and `keyword #`.
- [ ] Ask the same with **Vector only**. The `keyword #` label disappears.
- [ ] **Agent:** click "Compare the EDI primer and the NEMT operations document." Read its **Tool calls**.
- [ ] Ask who won the 2010 football World Cup. It should say it doesn't know.

## 7. Practise for the interview

**What happens between clicking Ask and seeing the answer?** Say it aloud without looking, then check section 3.

My answer:

