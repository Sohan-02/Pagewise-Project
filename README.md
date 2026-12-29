# Pagewise

An AI-powered platform for discovering books and generating concise summaries.

**Live demo:** https://pagewise-zeta.vercel.app/

## Features
- Sign up, log in and protected pages
- Book search
- AI-generated book summaries
- Saved summaries and personal library
- Reading history

## Tech Stack
- **Frontend:** React, JavaScript, HTML, CSS
- **Backend:** Supabase (Auth, Edge Functions)
- **AI:** OpenRouter API

## How It Works
The React app sends a request to a Supabase Edge Function. The function
calls OpenRouter and returns the summary, so the API key never reaches
the browser.

## Run Locally
1. Clone this repo and run `npm install`
2. Copy `.env.example` to `.env` and add your Supabase URL and anon key
3. Set the OpenRouter key as a Supabase secret:
   `supabase secrets set OPENROUTER_API_KEY=your_key`
4. Deploy the Edge Function with `supabase functions deploy`
5. Run `npm run dev`
