# AGENTS.md

## Overview
This n8n workflow takes a single idea and a tone and writes three platform-ready social media drafts from it: one for LinkedIn, one for X and one for Instagram. The result is returned as structured JSON with exactly three fields: `linkedin`, `x` and `instagram`.

## Model
Google Gemini (`gemini-3-flash-preview`), used through the Google Gemini Chat Model node in n8n.

## Workflow structure
Manual Trigger -> Edit Fields -> Basic LLM Chain -> Code in JavaScript

- **Manual Trigger** starts the run when you click Execute workflow.
- **Edit Fields** holds the two inputs: `idea` and `tone`.
- **Basic LLM Chain** sends the prompt to Gemini. A Structured Output Parser is attached to it, so the model must answer in the `linkedin` / `x` / `instagram` shape.
- **Code in JavaScript** checks the length of the X draft. If it is 280 characters or more, the node throws an error and the workflow fails visibly. Otherwise the three drafts pass through unchanged.

The length check is done in code because language models often miscount characters.

## How to run
1. Start n8n and import the workflow `.json` file (Workflow menu -> Import from file).
2. Open the Google Gemini Chat Model node and select or create your own Google Gemini (PaLM) API credential. No API key is stored in the workflow file.
3. Open the Edit Fields node and set `idea` and `tone`.
4. Click **Execute workflow**.
5. Open the Code in JavaScript node. The Output panel shows the three drafts.

## Example inputs used for testing
| idea | tone |
|---|---|
| Launching a free Python workshop for beginners | enthusiastic |
| Why I switched from manual reports to automation | professional |
| Why sleep beats last-minute cramming before exams | funny |

## Prompt
```
You are a social media writer.
Task: turn the idea below into three posts in the given tone.
Idea: {{ $json.idea }}
Tone: {{ $json.tone }}

Rules:
- linkedin: professional, 2-4 short paragraphs.
- x: UNDER 280 characters, strictly.
- instagram: a caption with 3-5 relevant hashtags.
Return only the structured output.
```

## Output schema
```json
{
  "linkedin": "A professional LinkedIn post",
  "x": "A short X post",
  "instagram": "An Instagram caption with hashtags"
}
```

## Notes
- If the X draft is too long, the Code node error shows the character count. Just run the workflow again.
- Credentials are managed by n8n and are never pasted into a node.