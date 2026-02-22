# 🤖 AI Newsletter Bot — n8n + Slack + OpenAI + Gmail

An automated newsletter generation workflow built with **n8n** that lets you create, preview, approve, and email AI-generated newsletters — all from Slack.

---

## 🎯 What It Does

Mention the bot in Slack → Choose a format → AI generates a newsletter → Preview it → Approve → Get it delivered via email.

### Workflow Overview

```
Slack Mention → Greeting & Format Choice → Wait for Reply → Read Choice
    → IF Structured → OpenAI (Structured Prompt) → Format → Post to Slack
    → IF Freestyle  → OpenAI (Freestyle Prompt)  → Format → Post to Slack
        → Merge → Wait for Approval → Read Reply
            → IF "yes" → Send via Gmail
            → IF "no"  → Ask to start over
```

---

## 🛠️ Tech Stack

| Component | Purpose |
|-----------|---------|
| **n8n** | Workflow automation engine |
| **Slack** | User interface — input, preview, and approval |
| **OpenAI (GPT-4.1-mini)** | Newsletter content generation |
| **Gmail** | Email delivery |

---

## 📋 Prerequisites

- n8n instance (self-hosted or cloud)
- Slack workspace with a bot app configured
- OpenAI API key
- Gmail account with OAuth2 configured in n8n

---

## ⚙️ Setup Instructions

### 1. Slack App Setup

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and create a new app
2. Under **OAuth & Permissions**, add these Bot Token Scopes:
   - `app_mentions:read`
   - `channels:history`
   - `chat:write`
3. Under **Event Subscriptions**, enable events and subscribe to:
   - `app_mention`
4. Install the app to your workspace
5. Copy the **Bot User OAuth Token**
6. Create a dedicated Slack channel (e.g., `#newsletter-bot`)
7. Invite the bot to the channel

### 2. n8n Credentials

1. **Slack**: Add a Slack API credential using the Bot User OAuth Token
2. **OpenAI**: Add your OpenAI API key
3. **Gmail**: Configure Gmail OAuth2 credential

### 3. Import the Workflow

1. Open n8n
2. Go to **Workflows** → **Import from File**
3. Upload the `slack-newsletter-bot.json` file
4. Update the following in each node:
   - **Slack nodes**: Select your channel from the dropdown
   - **Gmail node**: Update the recipient email address
   - **OpenAI nodes**: Verify your API credential is selected

### 4. Activate

1. Toggle the workflow to **Active**
2. Go to your Slack channel and mention the bot:
   ```
   @Newsletter Bot Generate a newsletter about AI trends
   ```

---

## 🔄 How It Works — Step by Step

### Step 1: Trigger
Mention the bot in Slack with a topic:
```
@Newsletter Bot Write a newsletter about cloud computing
```

### Step 2: Format Selection
The bot replies asking you to choose:
- **1** → Structured (headers, sections, bullet points)
- **2** → Freestyle (conversational, narrative style)

### Step 3: AI Generation
Based on your choice, the workflow sends the topic to OpenAI with the appropriate system prompt. A Code node safely extracts the AI response and formats it with a header and footer.

### Step 4: Preview & Approve
The bot posts the full newsletter in Slack for your review:
- Reply **yes** → sends it via email
- Reply **no** → prompts you to start a new request

### Step 5: Email Delivery
On approval, the newsletter is sent to the configured email address via Gmail.

---

## 🧩 Key Implementation Details

### Cleaning the Bot Mention
Slack sends mentions as `<@U0XXXXX>`. The workflow strips this using:
```javascript
rawTopic.replace(/<@[A-Z0-9]+>\s*/g, '').trim()
```

### Robust AI Output Extraction
The OpenAI node output structure can vary. The Code node uses a recursive search to find the generated text regardless of nesting:
```javascript
function findText(obj) {
  if (typeof obj === 'string' && obj.length > 200) return obj;
  if (Array.isArray(obj)) {
    for (const el of obj) {
      const found = findText(el);
      if (found) return found;
    }
  }
  if (obj && typeof obj === 'object') {
    for (const key of Object.keys(obj)) {
      const found = findText(obj[key]);
      if (found) return found;
    }
  }
  return null;
}
```

### Conversation Flow via Channel History
Since Slack doesn't natively support multi-step conversations in n8n, the workflow uses:
1. **Wait node** (60 seconds) — gives the user time to reply
2. **Channel History node** — fetches recent messages
3. **Code node** — parses the history to find the user's reply

---

## 📁 Project Structure

```
├── My_workflow.json          # Main n8n workflow (import this)
├── README.md                 # This file
```

---

## ⚠️ Known Limitations

- The Wait node has a fixed 30-second timeout — users must reply within that window
- The n8n community edition appends an automated footer to Slack messages
- The email is sent as plain text (Slack markdown is not converted to HTML)
- No retry loop yet — if the user rejects, they must start a new request

---

## 🚀 Future Improvements

- [ ] Add retry logic (allow 3 attempts before giving up)
- [ ] Convert newsletter to HTML for rich email formatting
- [ ] Add web search tool for real-time news gathering
- [ ] Support multiple email recipients
- [ ] Add scheduling (auto-generate weekly newsletters)
