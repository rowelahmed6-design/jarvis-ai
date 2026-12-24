# JARVIS, version 1: set up from your iPad

1. Unzip in the Files app (tap the zip).
2. github.com in Safari: new **private** repository, "uploading an existing file", select all the unzipped files, commit.
3. neon.tech: create a free project and copy the connection string.
4. platform.openai.com: create an API key, add billing and set a spending limit (a ChatGPT subscription does not cover this).
5. render.com: New > Blueprint > your repository. Enter:
   - APP_PASSWORD: long and unique, at least 12 characters
   - DATABASE_URL: the Neon string
   - OPENAI_API_KEY: your key
   - OPENAI_MODEL: a current model ID from OpenAI's models page that supports function calling in Chat Completions
6. Open your Render address in Safari, sign in, then Share > Add to Home Screen.

## Siri
In Shortcuts, create "Ask Jarvis":
1. Dictate Text
2. Get Contents of URL: https://YOUR-APP.onrender.com/api/siri, method POST, header x-siri-token = SIRI_TOKEN (copy from Render), JSON body text = Dictated Text
3. Get Dictionary Value: reply
4. Speak Text

Then say "Hey Siri, Ask Jarvis". Do not share the shortcut: it contains your token.

## Limits of version 1
- Approvals are recorded only. Nothing is executed, because no outside service is connected.
- No push notifications for reminders, and no Face ID yet.
- Free hosting sleeps when idle, so the first request can be slow.
