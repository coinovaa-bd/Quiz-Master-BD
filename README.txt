R...Quiz Master BD - Golden Edition - 1,049 Question Build

Files:
- index.html: app screen
- style.css: black & golden UI
- app.js: quiz gameplay + admin panel
- questions.js: 1,049 built-in questions (50 starter + 1,000 math practice questions)
- manifest.json + sw.js: basic install/offline support when hosted over HTTPS

Run on Android:
1. Extract this ZIP.
2. Upload the folder contents to GitHub Pages or another HTTPS static host.
3. Open the hosted index.html in Chrome.
4. Chrome menu > Add to Home screen / Install app (wording may vary).
5. For an APK, wrap the hosted app with an Android WebView/PWA packaging tool.

Admin:
- Tap the gear icon in the app.
- Initial password: admin123
- Change it from Admin Panel > Settings immediately.
- You can add and delete questions, export/import question backups, and reset scores. Built-in bank: 1,049 questions across categories, including 1,000 arithmetic practice questions in গণিত.

Important limitations:
- This is a front-end starter build. Questions and scores are stored in that browser/device (localStorage).
- The admin password is not secure against someone who can inspect/edit app files or browser storage. It is suitable for a private prototype only.
- A shared admin panel across devices, user accounts, cloud leaderboard, and secure control require a backend/database and authentication.
- No AdMob code is included. Add ads only after setting up a valid AdMob account and complying with its policies.


UPDATED QUESTION BANK
- At least 105 questions in each category: General Knowledge, Bangladesh, Science, History, Islamic Knowledge, Fun Quiz.
- 1,000 Math practice questions retained.
- Total built-in questions: 1630.
- Note: review factual content before public release; this is an offline starter question bank.
