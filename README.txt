BGSG Gemini Backend Setup

This backend keeps your Gemini API key safe. Do not put API keys inside index.html or GitHub Pages.

IMPORTANT:
If you pasted an API key in ChatGPT, WhatsApp, GitHub, or any public place, delete/revoke that key in Google AI Studio and create a new one.

Local test:
1. Install Node.js 18 or newer.
2. Open terminal in this folder.
3. Run: npm install
4. Copy .env.example to .env
5. Put your NEW Gemini key in .env as GEMINI_API_KEY=...
6. Run: npm start
7. Backend URL for software: http://localhost:8787/ai
8. In AI Assistant tab, paste this URL into Real AI URL and click Save, then Test.

Render deployment:
1. Create a new GitHub repo, for example bgsg-gemini-backend.
2. Upload these backend files.
3. On Render, create New > Web Service and select this repo.
4. Environment: Node
5. Build Command: npm install
6. Start Command: npm start
7. Add environment variables:
   GEMINI_API_KEY = your_new_gemini_api_key
   GEMINI_MODEL = gemini-flash-latest
   ALLOWED_ORIGINS = *
8. After deploy, use your Render URL with /ai at the end:
   https://your-service-name.onrender.com/ai

Software:
Use the BGSG_Logistics_AI_Assistant_Gemini.html file as your GitHub Pages index.html.
Paste the backend /ai URL into the AI Assistant tab.

Important:
WhatsApp cannot be sent silently from browser/backend. The software can generate and open the WhatsApp message; you must press Send.
