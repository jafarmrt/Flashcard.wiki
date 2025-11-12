# Technical Overview

This section is for developers and individuals interested in contributing to the project.

### 🏗️ Tech Stack

*   **Frontend:** React, TypeScript
*   **Styling:** Tailwind CSS (via JIT CDN)
*   **Local Database:** IndexedDB (managed with the `Dexie.js` wrapper)
*   **Backend & Proxy:** Vercel Serverless Functions (Node.js)
*   **Cloud Database:** Vercel KV (Redis)
*   **AI API:** Google Gemini API
*   **Dictionary APIs:** [Free Dictionary API](https://dictionaryapi.dev/), Merriam-Webster API

### 📂 Project Structure

*   `/components`: Contains all the React components that make up the UI.
*   `/services`: Core modules for managing application logic:
    *   `localDBService.ts`: Manages the Dexie.js database instance and schema migrations.
    *   `geminiService.ts`: Handles all communication with the Gemini API via the secure proxy.
    *   `dictionaryService.ts`: Logic for fetching and parsing data from the dictionary APIs.
    *   `srsService.ts`: Implements the Spaced Repetition algorithm.
    *   `gamificationService.ts`: Logic for XP, levels, streaks, and achievements.
    *   `dailyGoalsService.ts`: Manages daily goal generation and progress tracking.
*   `/api`: Contains the Vercel Serverless Function (`proxy.ts`) that acts as a secure backend.
*   `/public`: Contains static assets like `service-worker.js` and `manifest.json`.

### 🔐 Secure API Proxy (`/api/proxy.ts`)

To prevent exposing API keys on the client-side, all requests to external services (Gemini, Dictionary APIs, Vercel KV) are routed through a single serverless function. This proxy securely reads API keys from server-side environment variables (`process.env`) and forwards requests to their final destination. It also contains all the business logic for authentication and data merging.

### ☁️ Cloud Sync & Data Merging

The sync logic is designed to be robust and prevent data loss.

1.  **Trigger:** Any change to local data (cards, decks, profile, etc.) triggers a debounced `handleSync` call in `App.tsx`.
2.  **Request:** The client sends its entire dataset to the `/api/proxy` endpoint with a `sync-merge` action.
3.  **Merge Logic (Server-Side):**
    *   **Items (Cards/Decks):** The server performs a map-based merge. It combines cloud and client items, ensuring `isDeleted: true` flags are always respected to prevent "zombie" records from reappearing.
    *   **Logs (History/Achievements):** A `Set`-like merge is performed using a unique key (e.g., `cardId-date-rating`) to combine logs from all devices without duplicates.
    *   **User Profile:** The profile with the most recent `profileLastUpdated` timestamp is chosen as the authoritative source for text fields (name, bio), while progress metrics (XP, level) are merged by taking the maximum value from both client and cloud to prevent progress loss.
4.  **Response:** The server saves the newly merged dataset to Vercel KV and sends it back to the client.
5.  **Client Update:** The client completely replaces its local `IndexedDB` data with the merged data from the server to ensure consistency.