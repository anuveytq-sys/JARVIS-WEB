# JARVIS-WEB Gmail Intelligence setup

Gmail Intelligence adds a read-only Gmail connection and a compact animated email-triage panel to JARVIS-WEB.

## What it does

- The **GMAIL** control opens Google's own OAuth consent screen. The user must choose an account and explicitly approve the \`gmail.readonly\` scope.
- The **MAIL** control, or a command such as \`show my important emails\`, scans up to 50 messages from the current calendar month.
- JARVIS asks the selected AI provider to rank and summarize up to 10 important messages. It can return fewer when fewer messages warrant attention.
- The panel shows sender, subject, date, concise summary, and why a message was flagged. It does not send, delete, archive, mark read, or modify mail.
- Only message metadata and Gmail's short message snippet are retrieved; attachments and full message bodies are not downloaded.
- The selected OpenRouter or personal Gemini provider receives the snippets directly from the browser. Hosted JARVIS Gemini or BharatCode receives them through the hosted backend.

## Google Cloud configuration

1. In Google Cloud Console, create or select a project and enable the **Gmail API**.
2. Configure the OAuth consent screen. Add the account used for testing as a test user while the app is in Testing.
3. Create an OAuth Client ID of type **Web application**.
4. Add this exact authorized redirect URI (replace it only if your Render service URL is different):

   \`https://jarvis-web-ai-eov6.onrender.com/api/gmail/callback\`

5. In Render, set these private environment variables on the \`jarvis-web-ai\` service:

   - \`GOOGLE_CLIENT_ID\` — OAuth client ID
   - \`GOOGLE_CLIENT_SECRET\` — OAuth client secret
   - \`GOOGLE_REDIRECT_URI\` — exact callback URI registered above
   - \`GMAIL_FRONTEND_URL\` — \`https://anuveytq-sys.github.io/JARVIS-WEB/\`

6. Deploy/restart the Render service after saving the variables.

Google may require OAuth app verification for Gmail scopes before general public use. A project left in Testing can only authorize accounts added as test users and may show Google's unverified-app warning. Do not try to bypass Google's verification or consent screens.

## Privacy and session behavior

- Scope: \`https://www.googleapis.com/auth/gmail.readonly\`. JARVIS cannot send or modify email through this permission.
- The OAuth flow uses state validation and PKCE.
- Gmail access tokens are held only in the Render process's memory for the short life of the Google access token. They are not written to a database, browser storage, logs, or repository. A Render restart or token expiry requires reconnecting Gmail.
- The browser keeps only a short-lived opaque session ticket in \`sessionStorage\`; it is not a Google access token.
- Email snippets sent to an AI provider are subject to that provider's own data handling and privacy terms. Choose a provider you trust. JARVIS does not store the returned email summaries persistently.
- Connect only an account you own or are authorized to use. Never share your OAuth client secret or account credentials.

## Deployment verification

The GitHub Pages workflow checks the Gmail browser module and copies it into the published site. The Render backend health endpoint remains \`/api/status\`. A successful code deployment does not mean Gmail is configured: \`/api/gmail/status\` must return \`configured: true\`, and the Google consent flow must be completed by the account owner.
