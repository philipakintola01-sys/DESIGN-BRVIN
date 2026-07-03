# Setting Up Your Telegram Design Taste Logger 🤖

This guide explains how to connect your Telegram bot, Groq Vision API, and Google Drive/Sheets using the n8n workflow we created.

---

## Step 1: Create Your Telegram Bot
1. Open Telegram and search for `@BotFather`.
2. Send the command `/newbot`.
3. Give your bot a name (e.g., `DesignTasteLogger`).
4. Give it a username ending in `bot` (e.g., `my_taste_logger_bot`).
5. **Copy the API Token** provided by BotFather. You will need this for n8n.

---

## Step 2: Get Your Free Groq API Key
1. Go to [console.groq.com](https://console.groq.com/) and log in/sign up.
2. Go to **API Keys** on the left menu.
3. Click **Create API Key**, name it `n8n Vision`, and copy the key.

---

## Step 3: Run and Set Up n8n
Since you have Node.js and npm installed, you can start n8n directly from your terminal:

1. Open PowerShell and run:
   ```bash
   npx n8n --tunnel
   ```
   *(Note: The `--tunnel` flag is required so that Telegram's webhooks can reach your local n8n instance securely.)*
2. Open the URL shown in the terminal (usually `http://localhost:5678`) to set up your admin account.
3. Once in the dashboard:
   - Click **Workflows** -> **New workflow**.
   - Click the 3 dots in the top-right and select **Import from File**.
   - Select the file `n8n_telegram_workflow.json` on your Desktop.

---

## Step 4: Configure Credentials in n8n
Inside the imported workflow, double-click each of these nodes to link your credentials:

1. **Telegram Trigger** & **Get Photo Details** & **Reply to Telegram** nodes:
   - Click **Select Credentials** -> **Create New**.
   - Paste the **API Token** you got from BotFather.
2. **Analyze with Groq Vision** node:
   - Under **Authentication**, select **Generic Credential Type**.
   - Choose **HTTP Header Auth**.
   - Create a new credential:
     - **Name**: `Authorization`
     - **Value**: `Bearer YOUR_GROQ_API_KEY` (replace with your key).
3. **Upload to Google Drive** & **Write to Google Sheet** nodes:
   - Create new credentials and sign in with your Google account.
   - For **Upload to Google Drive**: select the parent folder where your `Good`, `Mid`, `Bad` folders live.
   - For **Write to Google Sheet**: paste the ID of your Google Sheet (the long string of letters/numbers in your sheet's URL).

---

## Step 5: Start Logging! 🚀
1. Turn on the workflow by toggling the switch in the top-right of n8n to **Active**.
2. Open a chat with your Telegram Bot.
3. Send an image of a design, and in the **caption**, start with `good`, `mid`, or `bad`, followed by your notes.
   - *Example caption:* `good clean typography and awesome red accent`
4. The bot will automatically:
   - Download the image
   - Analyze it using Groq Vision
   - Upload it to your Google Drive folder
   - Log the tags and notes into your Google Sheet
   - Reply to you with a confirmation message!
