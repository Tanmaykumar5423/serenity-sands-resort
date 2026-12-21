# Serenity Sands Luxury Resort

A luxury resort web application featuring AI-powered concierge chat, curated local guides, accommodations, dining showcases, and an interactive booking widget — built with **React**, **TypeScript**, **React Router**, **Vite**, and **Google Gemini** (`@google/genai`).

## Features & Structure

- **Pages** (`pages/`):
  - `HomePage.tsx` — Resort overview and highlights.
  - `AccommodationsPage.tsx` — Rooms, suites, and villas.
  - `DiningPage.tsx` — Culinary experiences.
  - `LocalGuidePage.tsx` — Curated nearby attractions and activities.
- **Components** (`components/`):
  - `Layout.tsx` — Shared navigation and page frame.
  - `BookingWidget.tsx` — Stay selection and booking interface.
  - `ChatBot.tsx` — AI concierge powered by `services/geminiService.ts`.
- **Deployment:** Includes `vercel.json` for SPA routing on Vercel.

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- A Google Gemini API key (for the AI concierge chatbot)

### Setup & Run

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env.local` file with your Gemini API key:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Build for production:
   ```bash
   npm run build
   ```

## Tech Stack

- **Frontend:** React 19, TypeScript 5.8, React Router 7, Lucide Icons
- **Build Tool:** Vite 6
- **AI SDK:** `@google/genai`
