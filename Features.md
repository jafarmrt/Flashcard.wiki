# Features

Lingua Cards is designed with a powerful set of tools to cover all the needs of a serious language learner.

### Content Management

*   **Full Deck & Card Management:** Easily create, edit, and delete your flashcards and decks. Deletions are "soft" deletes, ensuring data can be recovered during cloud sync if needed.
*   **CSV Import & Export:** Effortlessly import your cards from other applications or export them for backup. The parser is designed to handle standard CSV formats.
*   **Bulk Add with AI:** Input a list of words, and the app will automatically fetch details and generate complete flashcards for all of them concurrently, making the process fast and efficient.

### Learning System

*   **Spaced Repetition System (SRS):** An intelligent algorithm (`srsService.ts`) inspired by SM-2 schedules card reviews for optimal long-term retention.
*   **Customizable Study Sessions:** Before each session, choose to study only new cards, review cards, all due cards, or even cram all cards in a deck. You can also set a session limit.
*   **Type-in-the-Answer Mode:** For deeper learning, you can type the answer. The system uses a Levenshtein distance algorithm to accept answers with minor typos.

### Artificial Intelligence (AI)

*   **Automatic Card Generation:** Enter an English word, and the app uses the Gemini API to generate its Persian translation and contextual learning notes.
*   **Dual Dictionary Sources:** Fetch rich details like definitions, parts of speech, and example sentences from either the Free Dictionary API or the Merriam-Webster API.
*   **Offline Audio Pronunciation:** High-quality audio is fetched from the dictionary source, converted to a Base64 data URL, and stored directly on the card for instant offline playback.
*   **Pronunciation Feedback:** Record yourself saying a word and receive encouraging, corrective feedback in Persian from the `gemini-2.5-pro` model.
*   **Smart Quizzes:** The "Practice" feature uses `gemini-2.5-flash` to generate custom multiple-choice quizzes based on your newest, unstudied words.

### Gamification

*   **XP & Levels:** Earn Experience Points (XP) for creating cards, studying, and completing quizzes. Gaining XP increases your user level, with progress visualized on the main dashboard.
*   **Study Streak:** Maintain your learning momentum by studying every day. Your streak is prominently displayed to provide daily motivation.
*   **Achievements:** Unlock over a dozen medals and badges for reaching milestones like creating 50 cards, maintaining a 30-day streak, or mastering a deck.
*   **Daily Goals:** Receive 3 new, randomized goals each day (e.g., "Review 10 cards"). Completing them grants bonus XP, with an extra reward for finishing all three.

### Platform & User Experience

*   **Progressive Web App (PWA):** Install the app on your device for a native-like experience and enjoy full offline access to your data.
*   **User Accounts & Cloud Sync:** A secure username/password system ensures your progress is automatically synced between all your devices using Vercel KV as the cloud backend.
*   **Modern & Responsive Design:** Built with React and styled with Tailwind CSS for a smooth and beautiful UI on both desktop and mobile.
*   **Light & Dark Themes:** Customize the app's appearance to your liking, with a "System" option that follows your OS preference.