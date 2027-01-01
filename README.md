# FluentPath English Academy

Free bilingual English and IT career learning platform. / منصة مجانية لتعلم الإنجليزية والتأهيل المهني.

**Live site:** https://fluentpath-academy.github.io/

## Main modules

- General English, grammar, vocabulary, conversation, listening, reading and writing.
- School English (Grades 1–12), including primary and supplementary learning materials. Verify official curriculum alignment against current ministry publications before claiming it.
- IT English, Windows Server, business English and career roadmaps.
- Interview Center Pro: HR and technical practice, role selection, follow-ups, practice reports and local history.
- Virtual command labs: simulated evidence and troubleshooting; no access to real systems.
- Learning Hub: study plans, exams, progress, spaced review, local backup and transfer.
- Speech clarity lab: word comparison using optional browser recognition; not a phoneme, accent or pronunciation score.
- AI tutor: optional local models and browser speech, subject to device, memory, network and browser support. No paid API key is built into the source.

## Owner and maintenance guide / دليل الإدارة

| File | Purpose |
|---|---|
| index.html | Home page and main navigation |
| learning-hub.html | Progress, exams, review and backup |
| it-career-simulator.html | Technical scenarios and interview coach |
| career-roadmap.html | Role-based learning roadmaps |
| practice-studio.html | Interactive practice and virtual labs |
| speaking-academy.html | Speaking lessons and clarity lab |
| ai-chat.html | Optional AI tutor interface |
| primary-english.html / school-english.html | School learning materials |
| language-bank-data.js | Language bank content |
| academy-theme.css / academy-themes.css / academy-themes.js | Shared appearance and themes |
| manifest.webmanifest / sw.js | Installability and offline cache |

GitHub Pages serves the static HTML, CSS and JavaScript from this repository. Changes committed to the configured publishing branch are deployed through Pages; check the Actions tab for deployment status. For a local test, serve the project through a local HTTP server, not a file:// URL. Verify the homepage, course navigation, theme continuity, exam completion, local progress, speech controls and links before publishing. For offline tests, load online first, then disconnect and open a cached lesson. External AI models, voice recognition and video may still require internet.

## Data and privacy

Progress and preferences are saved in the current browser. Download a trusted learning backup in Learning Hub before clearing site data or changing devices. Transfer is manual; it is not cloud synchronization. Backup import should be tested using a non-production browser profile. Interview/word-match indicators are practice feedback, not a formal assessment or guarantee of employment. Training certificates are not accredited credentials.

This is a public static repository. Never commit API keys, passwords, private student records or recordings. Browser storage is not secure authentication. Real user accounts, cross-device synchronization and a privileged admin dashboard require an owner-controlled backend, authentication, authorization, privacy policy and appropriate storage rules. Do not implement security by hiding controls with JavaScript.

## Release checklist / قائمة الاختبار

- Check desktop and mobile layout, every theme, and keyboard navigation.
- Verify links and console errors on the deployed site.
- Run a complete interview and confirm the report and history.
- Test backup download and restore in a separate profile.
- Test microphone permission, text fallback and model download cancellation on actual phones.
- Check offline behavior after service-worker activation; bump the cache name when changing the static app shell.
- Keep official curriculum claims sourced and current; add original learning exercises rather than copying textbooks.
