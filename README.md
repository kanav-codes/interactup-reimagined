# InteractUp Reimagined (Team Alcaraz), free-plan version

public/index.html   main site; public/portal.html   verify, login, leaderboard, admin console
firestore.rules     paste into Firebase console (Firestore > Rules > Publish)
vercel.json         static hosting config and security headers

No Cloud Functions, no terminal needed. See the step-by-step in the chat.
Before the demo: Firestore > Rules must be published, roles/<your UID> must exist with role = admin.
