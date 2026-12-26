# Wegweiser Deutsch

A small web app for learning German, written in English.
I made it because I just started learning German and wanted to study it seriously, a bit like a game.

**Live site:** https://kentpratama.github.io/wegweiser-deutsch/

## Features

- **Learning path**: 20 units in 5 phases, each with vocabulary, reading and grammar.
- **Skill check**: 20 random questions to skip ahead to a later phase.
- **Article Trainer**: pick der, die or das, with 10 to 40 questions.
- **Writing and sentence practice**: choose phases and a level from 1 to 5.
- **Verb practice**: drills with levels from 1 to 5.
- **Number Drill**: practice German numbers in a range you choose.
- **Words and flashcards**: browse words by unit or flip through cards.
- **Library**: short stories and dialogs with translations.
- **Progress**: XP, streaks, stars and badges.
- **Accounts**: play as a guest or sign in with Google (needs Firebase setup).

## How it works

- Plain HTML, CSS and JavaScript in a single `index.html`. No framework and no build step needed to run it.
- Guest progress is saved in your browser with localStorage.
- Google sign-in uses Firebase Authentication. Signed-in progress is saved in Cloud Firestore.
- There is no custom backend server.

## Run it locally

```bash
git clone https://github.com/kentpratama/wegweiser-deutsch.git
cd wegweiser-deutsch
python3 -m http.server 8000
```

Then open http://localhost:8000.

Google sign-in is off until you add your own Firebase web config:

- Create a Firebase project and add a web app.
- Turn on Google in Authentication, and create a Firestore database.
- Paste the config into `FIREBASE_CONFIG` in `index.html`.
- Add your domain under Authentication, Settings, Authorized domains.
- Use Firestore rules that only let users read and write `users/{their uid}`.

## Credits

- [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque) by Mathieu Triay, SIL Open Font License.
- [Figtree](https://fonts.google.com/specimen/Figtree) by Erik Kennedy, SIL Open Font License.
- [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) by Tokotype, SIL Open Font License.
- [Firebase JavaScript SDK](https://github.com/firebase/firebase-js-sdk) by Google, Apache License 2.0.

## About me

I'm Christopher Kent Pratama, and people call me Kent.
You can find me on [LinkedIn](https://www.linkedin.com/in/christopher-kent-pratama/) and [GitHub](https://github.com/kentpratama).
