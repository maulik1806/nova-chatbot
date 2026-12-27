# Nova — Personal AI Assistant Chatbot (Publish-Ready Bundle)

This folder is ready to deploy as a static website (with PWA install support).

## Option 1: Netlify Drop (Fastest — 30 seconds)
1. Unzip this archive so you have the `nova-chatbot-publish` folder.
2. Go to https://app.netlify.com/drop
3. Drag and drop the folder onto the page to get a live HTTPS URL instantly.

## Option 2: GitHub Pages (Free + Easy Updates)
1. Create a public GitHub repository and upload `index.html`, `manifest.json`, and `icon.svg`.
2. Open **Settings -> Pages**, choose **Deploy from a branch** (`main` / root `/`), and click **Save**.

## Option 3: Cloudflare Pages
1. Open https://dash.cloudflare.com/ -> **Workers & Pages -> Create -> Pages -> Upload assets**.
2. Drop this folder to publish on a free `.pages.dev` URL.

## API Key Safety Note
Do not hardcode a private Gemini API key in `index.html`. Visitors can optionally enter their own key inside the in-app **Settings** modal (stored only in their browser), or use the built-in Smart Local Engine out of the box.
