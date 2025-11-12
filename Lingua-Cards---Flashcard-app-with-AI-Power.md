Welcome to the Lingua Cards Wiki!
Lingua Cards is a modern and intelligent flashcard application designed to make language learning an enjoyable, efficient, and motivating experience. This project is developed as a Progressive Web App (PWA), leveraging offline capabilities, cloud sync, and artificial intelligence to provide language learners with the best possible tools.
![alt text](https://user-images.githubusercontent.com/12345/screenshot.png)

(Here you can place an attractive screenshot of your app's main screen)
✨ Key Features
Intelligent Learning System (SRS): Utilizes a Spaced Repetition System algorithm to show you cards at the optimal time for review.
Powered by Gemini AI: Automatically generate translations, pronunciations, examples, and learning tips for new words.
Advanced Gamification: Stay motivated by earning XP, leveling up, maintaining your study streak, and unlocking achievements.
Cloud Sync: Access your flashcards and progress across all your devices with a single account.
Modern UX & Full Offline Functionality: Thanks to its PWA architecture, you can continue studying even without an internet connection.
📚 Wiki Navigation
[Features](https://www.google.com/url?sa=E&q=#features): A complete overview of all application features.
[Getting Started](https://www.google.com/url?sa=E&q=#getting-started): A step-by-step guide for new users.
[Technical Overview](https://www.google.com/url?sa=E&q=#technical-overview): Information for developers and contributors.
Features Page
Features
Lingua Cards is designed with a powerful set of tools to cover all the needs of a serious language learner.
Content Management
Full Deck & Card Management: Easily create, edit, and delete your flashcards and decks.
CSV Import & Export: Effortlessly import your cards from other applications or export them for backup.
Bulk Add: Input a list of words, and the app will automatically generate complete flashcards for all of them.
Learning System
Spaced Repetition System (SRS): An intelligent algorithm for scheduling card reviews to ensure long-term retention.
Customizable Study Sessions: Choose whether you want to study new cards, cards due for review, or all cards in a deck.
Type-in-the-Answer Mode: For deeper learning, you can type the answer instead of just viewing it.
Artificial Intelligence (AI)
Automatic Card Creation: Simply enter an English word, and its Persian translation, learning notes, example sentences, and dictionary information will be generated automatically by Gemini.
Audio Pronunciation: High-quality audio pronunciation is generated and stored for each card, making it available offline.
Pronunciation Feedback: Record your voice and let the AI provide feedback on your pronunciation.
Smart Quizzes: In the "Practice" section, the AI generates multiple-choice quizzes based on your new words.
Gamification
XP & Levels: Earn experience points (XP) for various activities in the app and level up.
Study Streak: Maintain your learning momentum and get rewards for studying every day.
Achievements: Unlock various medals and achievements by reaching specific milestones.
Daily Goals: Receive 3 new goals each day to earn bonus XP.
Platform & User Experience
Progressive Web App (PWA): Install the app on your device and enjoy its full offline capabilities.
User Accounts & Cloud Sync: Your progress is automatically synced between all your devices.
Modern & Responsive Design: A smooth and beautiful user experience on both desktop and mobile.
Light & Dark Themes: Customize the app's appearance to your liking.
Getting Started Page
Getting Started
Follow this simple guide to start using all the features of Lingua Cards in no time.
1. Create an Account
When you first open the app, you will be prompted to create an account with a username and password. This account allows you to securely store all your data in the cloud and access it from any device.
2. Create Your First Deck and Flashcard
Creating a Deck: Decks are created automatically when you add a new card. Simply enter the desired deck name in the "Deck" field while creating a card. If a deck with that name doesn't exist, it will be created for you.
Creating a Card:
On the main "Decks" screen, click the "Add Card" button.
In the "Front" field, enter the English word you want to learn.
Click the "✨ AI Generate Persian" button to automatically generate the translation and notes.
Click the "Fetch Details" button to add dictionary information like definitions, examples, and audio pronunciation.
Review the information and click "Save Card."
3. How to Study
On the main screen, click the "Study" button next to any deck.
A modal window will appear where you can customize your study session (e.g., study only new cards).
After viewing the front of the card, flip it to see the answer. Based on how well you knew the word, select one of the options: "Again," "Good," or "Easy." The SRS will use your choice to schedule the next review.
4. Understanding the Gamification System
Main Dashboard: At the top of the Decks screen, you can see your level, XP, and study streak.
Daily Goals: New goals appear on this screen every day. Complete them to earn extra XP.
Profile & Achievements Page: From the Settings menu, you can access your profile and the full list of achievements you have unlocked.
Technical Overview Page
Technical Overview
This section is for developers and individuals interested in contributing to the project.
🏗️ Tech Stack
Frontend: React, TypeScript
Styling: Tailwind CSS
Local Database: IndexedDB (via Dexie.js)
Backend & Proxy: Vercel Serverless Functions (Node.js)
Cloud Database: Vercel KV (Redis)
AI API: Google Gemini API
📂 Project Structure
/components: Contains all the React components that make up the UI.
/services: Core modules for managing application logic, such as:
localDBService.ts: Manages the IndexedDB database.
geminiService.ts: Communicates with the Gemini API via the proxy.
srsService.ts: Implements the Spaced Repetition algorithm.
gamificationService.ts: Handles logic for XP, levels, and achievements.
/api: Contains the code for the Vercel Serverless Function, which acts as a secure proxy for APIs.
🔐 Secure API Proxy
To prevent exposing API keys on the client-side, all requests to external services (Gemini, Dictionary APIs, Vercel KV) are routed through a proxy at /api/proxy. This proxy, implemented using Vercel Serverless Functions, securely reads API keys from server-side environment variables and forwards requests to their final destination.
☁️ Cloud Sync Logic
The synchronization logic is designed to be non-intrusive while ensuring data integrity:
Any change to local data (cards, decks, progress) triggers an automatic sync after a short delay.
The request is sent to the proxy, which executes the merge logic between the client's data and the data stored in the cloud (Vercel KV).
The merge logic is designed to prevent accidental data deletion and always preserve the most recent changes (e.g., using timestamps for profile info and unique IDs for other items).
The merged data is sent back to the client, and the local database is updated accordingly.