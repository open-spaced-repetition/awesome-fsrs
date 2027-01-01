[<img src="https://github.com/open-spaced-repetition/fsrs4anki/assets/32575846/9efb2ca5-51bd-411d-9694-a77b09f51fa7" align="left" width="64" height="64">](https://github.com/open-spaced-repetition/awesome-fsrs)

# Awesome FSRS [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

A curated list of awesome FSRS implementations, papers and resources. Feel free to suggest new projects in Issues or PR directly.

## Implementation

- Python
  - Scheduler (v6) + Optimizer: [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs)
  - Scheduler (v5): [rs-fsrs-python](https://github.com/open-spaced-repetition/rs-fsrs-python)
  - Optimizer (v6): [fsrs-optimizer](https://github.com/open-spaced-repetition/fsrs-optimizer)
  - Optimizer (v6): [fsrs-rs-python](https://github.com/open-spaced-repetition/fsrs-rs-python)
  - [Deprecated] Optimizer: [fsrs-optimizer-tiny](https://github.com/open-spaced-repetition/fsrs-optimizer-tiny)
- Rust
  - Scheduler (v5): [rs-fsrs](https://github.com/open-spaced-repetition/rs-fsrs)
  - Scheduler (v6-v7) + Optimizer: [fsrs-rs](https://github.com/open-spaced-repetition/fsrs-rs)
    - Run in browsers: [fsrs-browser](https://github.com/open-spaced-repetition/fsrs-browser)
    - Optimizer for Node.js, browsers & Cloudflare Workers: [binding](https://github.com/open-spaced-repetition/ts-fsrs/tree/main/packages/binding)
- TypeScript
  - Scheduler (v3-v7): [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs)
- Go
  - Scheduler (v5-v6): [go-fsrs](https://github.com/open-spaced-repetition/go-fsrs)
- Java
  - Scheduler (v5): [rs-fsrs-java](https://github.com/open-spaced-repetition/rs-fsrs-java)
- Scala
  - Scheduler (v6): [fsrs4s](https://github.com/jwbargsten/fsrs4s)
- C
  - Scheduler (v5): [rs-fsrs-c](https://github.com/open-spaced-repetition/rs-fsrs-c)
- Nodejs
  - Scheduler (v5): [rs-fsrs-nodejs](https://github.com/open-spaced-repetition/rs-fsrs-nodejs)
- Dart
  - Scheduler (v4.5): [dart-fsrs](https://github.com/open-spaced-repetition/dart-fsrs)
- Swift
  - Scheduler (v5-v6): [swift-fsrs](https://github.com/open-spaced-repetition/swift-fsrs)
- Clojure/ClojureScript
  - Scheduler (v4): [cljc-fsrs](https://github.com/open-spaced-repetition/cljc-fsrs)
- Ruby
  - Scheduler (v4): [rb-fsrs](https://github.com/open-spaced-repetition/rb-fsrs)
- Kotlin
  - Scheduler (v6): [FSRS-Kotlin](https://github.com/open-spaced-repetition/FSRS-Kotlin)
  - Scheduler (v4): [android-fsrs](https://github.com/open-spaced-repetition/android-fsrs)
- Elixir
  - Scheduler (v4): [ex_fsrs](https://github.com/open-spaced-repetition/ex_fsrs)
- OCaml
  - Scheduler (v5): [ocaml-fsrs](https://github.com/chaosarium/ocaml-fsrs)
- Lisp
  - Scheduler (v6): [lisp-fsrs](https://github.com/open-spaced-repetition/lisp-fsrs)
- Haskell
  - Scheduler (v7): [haskell-fsrs](https://github.com/kutyel/haskell-fsrs)

## Application

### General Flashcard

#### [AceCards](https://acecards.app/)

  AceCards is a native flashcard app for iPhone, iPad, Mac, and Apple Watch on the [App Store](https://apps.apple.com/app/apple-store/id6819366772?pt=128636440&ct=awesome_fsrs&mt=8). Built around FSRS 4.5 with offline storage and private iCloud sync (no account required), it imports standard Anki `.apkg` decks and Quizlet lists, includes native Image Occlusion and an on-device Photo OCR textbook scanner, and ships with a 365-day review heatmap. Core flashcards, `.apkg` import, and FSRS 4.5 reviews are free; optional PRO adds unlimited OCR, iCloud sync, and advanced stats.

#### [Anchrs](https://anchrs.com/)

  Anchrs is an AI-native flashcard marketplace and study app for the web, ChatGPT, Claude, and Apple devices (iPhone, iPad, and Mac on the [App Store](https://apps.apple.com/us/app/anchrs/id6747633811)). Learners and instructors can create, share, and review flashcards across ChatGPT, Claude, the website, and Apple devices with one account (18+), or import Anki `.apkg`/`.colpkg` decks. It connects to AI assistants through a remote [MCP server](https://anchrs.com/integrations/mcp). Creating and reviewing ordinary flashcards is free; Anki imports are free up to the account allowance, with optional Anchrs Premium for larger imports.

- Uses its own Ruby implementation of FSRS-6 (21 default parameters) on the server for all shared-account reviews across web, ChatGPT, Claude, and signed-in Apple clients, validated against `py-fsrs` 6.3.4 reference vectors.
- Default 90% desired retention, 36,500-day maximum interval, and deterministic interval fuzzing. No optimizer runs yet, so default FSRS-6 weights are used.
- Four ratings (Again, Hard, Good, Easy). No learning steps: Again leaves a card due immediately, and same-day repeats use FSRS-6 short-term stability (where only Again can lower stability).
- Imported Anki decks preserve FSRS memory state when present or replay the card's Anki review log to seed FSRS-6 state.

#### [Anki](https://apps.ankiweb.net/)

  Free and open source, content-agnostic flashcard application for Windows, Mac, Linux, iPhone, and Android. Supports text, images, audio, videos, and scientific markup (via LaTex). Offers free synchronization service using AnkiWeb, with community-shared add-ons and decks.

- FSRS available as an opt-in feature replacing the default SM-2 algorithm.
- Additionally, this [add-on](https://ankiweb.net/shared/info/759844606) offers a variety of extra features, such as Postpone, Advance, Load Balancing and Easy Days.

#### [Avorio](https://avorio.ai/)

  Avorio is a native flashcard app for macOS and iPhone built around FSRS-5. It imports Anki `.apkg` and `.colpkg` files with scheduling state, review history, media, tags, note types, cloze deletions and image occlusion cards intact, so decks resume on the schedule they were already on instead of resetting to new, and exports back to `.apkg`. Cards live in a local SQLite database and the review path makes no network calls, so it works offline and does not require an account. The flashcard app, FSRS-5, Anki import/export, local AI via Ollama, and offline mode are free; optional subscriptions add cloud AI generation and Mac-to-iPhone sync.

- FSRS-5 is the default scheduler. SM-2 is available per deck, and switching between them does not reset progress.
- On import, Avorio can fit FSRS parameters to your own Anki review log rather than using generic defaults.
- Avorio uses its own FSRS-5 implementation in a shared Rust core, exposed to SwiftUI through [UniFFI](https://github.com/mozilla/uniffi-rs).

#### [Azri](https://azri.app/)

  Azri (formerly Simple Anki) is a flashcard app for iPhone and iPad, free on the [App Store](https://apps.apple.com/app/apple-store/id1625870857?pt=124486958&ct=awesome-fsrs&mt=8). It makes cards from notes, photos and PDFs with AI, imports Anki `.apkg` decks and CSV files, and has an [MCP server](https://azri.app/mcp/) so Claude, ChatGPT and other AI apps can save cards to your decks. Reviews, manual cards and imports are free with no card limit; an optional Pro subscription adds cloud sync, unlimited AI generation, a web app and the MCP server.

- Uses [swift-fsrs](https://github.com/open-spaced-repetition/swift-fsrs) (FSRS-5) on iPhone and iPad. The web app uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 4.7, also FSRS-5, with the same presets.
- Default FSRS-5 parameters. No optimizer runs, so the weights aren't fitted to your review history.
- Presets: Default (90% desired retention, 365-day maximum interval), Aggressive (95%, 90 days) and Relaxed (85%, 365 days). Custom sets desired retention from 80% to 99%, a maximum interval of 30, 90, 180 or 365 days, and turns fuzz and short-term scheduling on or off.
- Anki imports bring over the text of two fields per note as new cards. Review history and media aren't imported, so FSRS starts from your first review in Azri.
- Cards saved through the MCP server start in the FSRS new state, like cards made in the app.

#### [Cognito](https://cognitosystem.com/)

  Cognito is a native study app for iPhone, iPad and Mac with an Apple Watch companion, free on the [App Store](https://apps.apple.com/app/id6739693298). It makes editable flashcards with AI from a topic, pasted text or a photo, imports Anki `.apkg` decks, and syncs through iCloud without an account. An Exam Plan turns an exam date and the current FSRS schedule into a daily target without changing the schedule itself. Manual cards, FSRS review, Exam Plans and 10 AI generation batches a month are free with no card limit; an optional Premium subscription adds more AI generation, PDF, audio and web sources, and an AI tutor.

- Uses its own Swift implementation of FSRS-6 (21 parameters) on iPhone, iPad and Mac.
- On iPhone and iPad, an on-device optimizer fits the parameters to your own review history once you have about 200 reviews. It keeps the fitted parameters only if they predict your reviews better than the defaults. The Mac app uses the default parameters.
- Desired retention is set on iPhone and iPad from 70% to 97%; the default is 90%. Four ratings: Again, Hard, Good and Easy.
- Intervals of three days or more get Anki-style fuzz. Same-day reviews use FSRS-6 short-term scheduling.
- Anki imports render note templates, including cloze deletions, and bring over images and tags. Review history, scheduling state and audio aren't imported, so FSRS starts from your first review in Cognito.

#### [Cramdeck](https://cramdeck.fyi/)

  Cramdeck is a free, open-source (MIT) web flashcard app for students, with flashcards, learn, match and practice tests. You can make a set without an account and it stays in your browser; signing up syncs it across devices. It imports pasted exports from Quizlet, Knowt and Anki, installs to the home screen and works offline. Source on [GitHub](https://github.com/dimpy-labs/cramdeck).

- Uses its own small JavaScript implementation of FSRS-6, with default parameters and 90% desired retention. No optimizer runs, so the weights aren't fitted to your review history.
- Four ratings (Again, Hard, Good and Easy) in review, with learning steps and no fuzz.
- A set can have an exam date: no card is scheduled past it, and the last three days go to your weakest cards.
- Pasted imports bring over card text only, so FSRS starts from your first review in Cramdeck.

#### [Deckmere](https://deckmere.com/)

  Deckmere is a native flashcard app for iPhone, iPad and Android, on the [App Store](https://apps.apple.com/app/apple-store/id6801221665?pt=129052259&ct=awesome-fsrs&mt=8) and [Google Play](https://play.google.com/store/apps/details?id=nl.oomny.cardpile). It imports Anki `.apkg` and `.colpkg` packages with images, audio, cloze cards, tags and subdecks, and exports back to Anki or CSV. Studying, import, export and backup are free with no card limit and no account. A one-time purchase adds the tools to make cards with images, audio, cloze and image occlusion, or from PDFs and photos. Closed source.

- FSRS-6 through [swift-fsrs](https://github.com/open-spaced-repetition/swift-fsrs) on iPhone and iPad, and a Kotlin port of the same commit on Android that is tested against values measured from the Swift library.
- From 1,000 reviews on, the app can fit the parameters to your own history on the device, with a port of the [fsrs-rs](https://github.com/open-spaced-repetition/fsrs-rs) optimizer. Every fifth card is held out, and the fitted parameters are only used if they predict those reviews at least as well as the defaults.
- Desired retention is set per deck from 70% to 97%; the default is 90%. Four ratings, each with its next interval shown before you tap. Fuzz is on.
- If you keep your Anki progress on import, cards keep their FSRS memory state. A card without one gets its complete review log replayed. A card with an incomplete log starts fresh and is listed in the import report.
- A separate self-check asks how sure you are before it shows the answer. It leaves the FSRS schedule alone.

#### [DecksMD](https://decksmd.app/)

  DecksMD turns markdown notes into flashcards: headings, tables and `==highlights==` in a folder of `.md` files become cards, with no separate deck to build. It is an app for iPhone and iPad (one-time purchase) and Android (free), and an Obsidian plugin (free, open source). It imports Anki `.apkg` decks with media and review history. An optional subscription adds AI card generation; your own API key works too.

- FSRS-6 is the scheduler, in its own TypeScript implementation ([decks-core](https://github.com/dscherdi/decks-core), AGPL-3.0).
- The Obsidian plugin trains the FSRS-6 parameters on your own review history, on the device.

#### [Deckumi](https://deckumi.app/fsrs-flashcards)

  Deckumi is a web flashcard app that uses AI to create editable question-and-answer and cloze cards from PDFs and text notes, which you can check against their source before studying. The interface is available in 14 languages. Fixed examples are free to explore; AI generation uses credits from paid monthly memberships.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 5.4.2 (FSRS-6) with default parameters and 90% desired retention. No optimizer runs, so the weights aren't fitted to your review history.
- Four ratings: Again, Hard, Good and Easy.
- There is no Anki or Quizlet deck import, so FSRS starts from your first review in Deckumi.

#### [Discito](https://discito.app)

  Discito is a native iOS flashcard app built around FSRS-6, with iCloud sync, on-device AI card generation, lecture-audio-to-flashcards, image occlusion authoring, and full-fidelity `.apkg` import/export. One-time purchase, no subscription.

  Discito uses its own Swift FSRS-6 port (validated for parity against [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs)), with the parameter optimizer bridging [fsrs-rs](https://github.com/open-spaced-repetition/fsrs-rs) via swift-bridge FFI.

#### [downpat](https://getdownpat.app/en)

  downpat is a free web flashcard app with a catalog of ready-made topics on English vocabulary and grammar, history and general knowledge. Your own cards take formatted text, pictures, audio, video, cloze gaps and diagrams drawn on your own pictures. It imports Anki `.apkg` decks with their media and cloze gaps and exports cards back to an Anki deck.

- SM-2 is the default scheduler. FSRS-6 can be switched on in the profile or for a single topic, with an adjustable desired retention.
- FSRS-6 is implemented in PHP after [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs), with the default parameters and day intervals.

#### [Dushed](https://dushed.com/)

  Dushed is a web app that keeps your flashcards, notes, bookmarks, web feeds, Kindle highlights and files in one private library. A flashcard can refer to the note, web page, file or PDF page that it came from, and these references show during a review. Full-text search covers the whole library, including the text inside PDF files. A [demo](https://demo.dushed.com) is available without an account.

- Uses its own Go implementation of FSRS.
- Three ratings: Forgot, Good and Easy. Each rating shows the next due date before you select it.
- Imports Anki decks or CSV files. You can export flashcards as CSV or `.tar` at any time.
- The rest of the library:
  - Notes in Markdown, with images, code and attached files.
  - Kindle highlights and notes, imported from the Kindle notebook.
  - Web feeds (RSS, Atom and JSON Feed), with OPML import and export.
  - Bookmarks, with browser HTML and CSV import and export.
  - Files of any type; images, PDF, audio and video open in the browser.
- Flashcards need the Pro plan ($12/month). But there's a generous 30-day trial with no credit card required. Bookmarks are free up to 10,000.

#### [Etch](https://etch.barteknowak.com/)

Etch is a spaced-repetition flashcard app for Android whose cards come to you: when a card is due, it pops up over whatever you're doing as you unlock your phone, on a timer, or when you open an app you chose. It also has ordinary study sessions, cloze and image-occlusion cards, and ready-made decks, including language courses with audio. No account; the collection stays on the phone. Free, with a one-time Pro purchase. Closed source. On [Google Play](https://play.google.com/store/apps/details?id=com.barteknowak.etch).

- FSRS-6 ported to Kotlin from fsrs-rs, with the 21 default parameters of fsrs-rs 6.6.2; desired retention is a setting. No per-user optimizer.
- Two grades, Again and Good (shown as "Not quite" and "Got it"). Intervals are whole days, with py-fsrs's fuzz range, seeded per answer.
- A reversible card keeps a separate schedule for each direction.
- Imports Anki `.apkg` and `.colpkg` with each card's FSRS memory state and due date; a card without one gets a stability estimated from its interval and a difficulty from its ease.
- Pro can give each group of cloze blanks or occlusion masks its own schedule.

#### [Etude](https://zibhelina.github.io/etude/)

  Etude is a free, open-source (MIT), self-hosted flashcard app where every card type is a small program. A card can generate fresh numbers to compute on every review, ask you to find the checkmate on a real board, play a chord on a piano, drag events onto a timeline, or draw a diagram; open answers can be graded by AI (your own API key, a local endpoint, or Sign in with ChatGPT), or not at all. It runs in the browser on desktop and phones (with a one-click Mac app), stores everything in a local SQLite database, and every action is also a CLI command with JSON output, so an AI agent can build and manage your decks. Source on [GitHub](https://github.com/Zibhelina/etude).

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) for FSRS-6 scheduling, with learning steps, fuzz and per-deck retention, limits and weights.
- A deck can have an exam deadline: no card is scheduled past it, and cards you already know get one last review before it.
- Imports Anki `.apkg` and `.colpkg` files with review history and media.

#### [Flipnem](https://flipnem.com/)

An Anki compatible online Flashcard platform that supports PWA install.

- Mnemonics, Deck Encryption, Deck Sharing, and an optional public profile to show off your progress
- An MCP server that allows user to connect their own AI agent to their collections for quizzing, deck management, and mnemonic reinforcement.
- Free and paid tiers
- FSRS scheduled flashcard reviews that rely on [rs-fsrs](https://github.com/open-spaced-repetition/rs-fsrs)

#### [Klappa](https://klappa.app/)

Klappa is a free flashcard app for the web and macOS, built by a dental student for medical and dental students. It imports Anki `.apkg` decks with their note types, media and each card's schedule, and any Klappa deck can be studied as flashcards, multiple choice, typed answers or a graded test.

- FSRS-6 via [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) for every review. Klappa decks target 95% retention with a 60-day maximum interval; decks studied through the Anki Portal keep their own FSRS settings.
- An extra scheduling layer, FMSR-1, can adjust the next interval of a review card that has at least three reviews of history; in every other case the FSRS-6 schedule is used unchanged.
- Free with no paid tier; the Mac app studies offline; an MCP server lets Claude or ChatGPT create cards in your decks.

#### [Loudwalk](https://loudwalk.com)

  Loudwalk is a native iPhone and Mac flashcard app that asks your cards out loud: it speaks the day's due cards, listens to your spoken answer, grades it against the answer written on the card, and schedules it. It imports Anki `.apkg` and `.colpkg` files with media, review history and each deck preset's FSRS parameters, so the queue is the one you left, and the Mac app writes a `.colpkg` or an `.apkg` to go back. Reviewing on screen is free; the voice tutor is a subscription.

- FSRS-6, with the parameters and desired retention of each Anki deck preset; 17- and 19-value sets left by FSRS-4.5 and FSRS-5 are read the way Anki reads them. No optimizer runs in the app.
- The memory model is a Swift port of [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs). Around it, the rules of Anki's v3 scheduler (learning steps, fuzz, daily limits, queue order) are held on every build to answers recorded from Anki itself: 750 answer transitions, 2,862 fuzz draws and 8 queue snapshots replay identically.

#### [Markji](https://www.markji.com/)

  Markji is a flashcard application designed to help users efficiently memorize and retain information. It's particularly popular for language learning, exam preparation, and other memorization-heavy subjects. The app is developed by MaiMemo Inc., the company also behind the popular language-learning APP in China, [MaiMemo](https://www.maimemo.com/).

- Markji uses the MMX algorithm, a variant of FSRS developed by the same creator.

#### [MedAnkiGen](https://medankigen.com/)

> Turns lecture slides and notes into Anki cards and practice exam questions, for medical and healthcare students.

- FSRS schedules review of the practice exam questions inside the web app; flashcards are exported as .apkg to study in Anki.
- Uses its own TypeScript implementation of FSRS-5 based on [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs), with 90% desired retention and four ratings. No optimizer runs, so the weights aren't fitted to your review history.

#### [Mochi Cards](https://mochi.cards/)

  **Mochi Cards** is a modern, Markdown-powered flashcard app available on Web, Desktop (Windows/macOS/Linux), and Mobile (iOS/Android).  

- Use **Markdown** to create flexible, multi-sided flashcards and notes  
- Create links between cards and notes, embed images/audio/video, cloze deletions  
- Study using **Spaced Repetition** and optional **FSRS algorithm** for smarter scheduling  
- Offline-first by default; sync securely across devices with a **Pro** subscription  
- Import Anki decks or export `.mochi` packages for backup and sharing

#### [MySummaries](https://mysummaries.app)

  MySummaries builds a spatial study board from a learner's own material — PDFs, slides, pasted text and photos of handwritten pages — and generates the review material from that board rather than from a shared deck. Alongside flashcards it writes timed written papers, audio lectures with word-level read-along, and a spoken oral examiner that asks follow-up questions over WebRTC and marks the transcript against a rubric. Web and iOS, free tier with usage-metered credits after that.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) for FSRS-6 scheduling with the default weights, across per-topic, per-subject and cross-subject due queues.
- `enable_short_term: false` — a lapsed card comes back within the same session through the drill queue rather than as a sub-day `due`.
- `enable_fuzz: true` and `maximum_interval: 365`, so a batch of cards generated together stops arriving together, and nothing is scheduled beyond a year.
- Questions missed in a written paper or an oral are turned back into cards automatically, deduplicated against the existing deck.

#### [OpenStudy](https://github.com/dylanduong-work/OpenStudy)

OpenStudy is a free, MIT-licensed app that turns lecture recordings and course materials into flashcards. Learners can replay the cited passage or check the source excerpt before adding a card to review. The app runs locally and exports checked cards as Anki decks.

- Uses [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs) 6.3.5 with four ratings (Again, Hard, Good, Easy) and interval fuzzing disabled.
- Stores due dates and scheduling state on the learner's computer.

#### [Origa](https://github.com/yurvon-screamo/origa)

  Open source Japanese learning app for desktop (Windows, Linux, macOS) and Android. Built-in dictionaries, kanji, grammar, and phrases — all scheduled with FSRS. Russian and English. Offline-first.

- Uses [fsrs-rs](https://github.com/open-spaced-repetition/fsrs-rs) for FSRS-6 scheduling.

#### [Pomki](https://pomki.app/en/)

Pomki is a spaced repetition flashcard app for students, on iPhone, iPad and Android, with a web app for the computer. Reviews open and save offline, and sync on their own when the network comes back.

- FSRS-6 via [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs), the same scheduling code on the device and on the server; the parameters are optimized from your review history with [@open-spaced-repetition/binding](https://github.com/open-spaced-repetition/ts-fsrs/tree/main/packages/binding), or pasted from Anki®.
- Exams: give one a date and its courses, and new cards are spread so everything is introduced before the exam; a card that would come back after the exam day comes back before it.
- Imports Anki® `.apkg` decks with media and review history, and cards written as text; exports `.apkg` with the schedule at any time.
- 30-day free trial, then a subscription; the export stays free.

#### [prettysmart](https://pretty-smart.app)

  prettysmart (formerly SpacedCards) is a flashcard app for iPhone and iPad that locks the apps you pick until you review a few due cards. AI writes the cards from notes, photos or a PDF, and you can study offline.

  prettysmart uses [dart-fsrs](https://github.com/open-spaced-repetition/dart-fsrs).

#### [Quanta Study](https://quanta-study.de/en)

  Quanta Study is a browser-based flashcard and exam-preparation app. Learners can create cards manually or use AI-assisted authoring from study documents. Source references help learners check generated material; the app also supports LaTeX and multiple-choice quizzes.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) for FSRS-6 scheduling. Three review ratings map to Again, Hard and Good; the scheduler is configured with 90% desired retention and interval fuzzing.
- [Imports question-and-answer text](https://quanta-study.de/en/import-flashcards) from Anki `.apkg`, CSV, TSV and TXT files as new cards with a fresh Quanta review schedule.
- The free Starter plan includes manual card creation, supported imports and FSRS reviews within topic and card limits. Paid plans expand AI usage and study features.

#### [Read Frog](https://www.readfrog.app/?utm_source=github&utm_medium=readme&utm_campaign=awesome-fsrs&utm_content=en)

  Read Frog is an AI-powered language-learning platform centered on an open-source browser extension. It turns web pages and videos into an immersive study experience with bilingual page translation, streaming selection translation, context-aware explanations and article analysis, text-to-speech, and YouTube subtitle generation and translation—even for videos without captions. Users can bring their own models from more than 20 AI providers or use Read Frog's built-in AI.

- Custom AI Actions turn selected text into reusable tools for dictionaries, explanations, rewriting, and other workflows; their structured results can be mapped directly into Notebase.
- Vocabulary, definitions, example sentences, translations, and reading notes can be saved without leaving the current page, then converted into flashcards with customizable templates.
- A sync engine keeps cards, review logs, and scheduling state synchronized across devices and renders review sessions from live synchronized data.
- Its end-to-end spaced-repetition system uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) with the FSRS-7 model, middleware-based scheduling, and policy-driven review queues. A per-Notebase optimizer personalizes scheduling from review history.
- See [pricing](https://www.readfrog.app/pricing?utm_source=github&utm_medium=readme&utm_campaign=awesome-fsrs&utm_content=en) and the public [roadmap](https://feedback.readfrog.app/roadmap?utm_source=github&utm_medium=readme&utm_campaign=awesome-fsrs&utm_content=en).
- The [GPLv3-licensed browser extension](https://github.com/mengxi-ream/read-frog) is available for Chrome, Edge, and Firefox.

#### [Recall](https://recall.cards/)

  Recall is a powerful flashcard app for the web. It imports Anki decks, generates cards with AI, and comes with a free library of community-made decks. Decks can also be built and edited from Claude and other AI assistants through its MCP server. 

- Recall uses its own TypeScript implementation of FSRS-4.5.
- Default target retention is set to 90%.

#### [Rember](https://www.rember.com/)

  A simple yet powerful spaced repetition system designed to help you remember more. It uses AI to automatically generate cards and FSRS-5 to schedule your reviews.

  Rember uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs).

#### [Retenia](https://phoenixflow.co.uk/retinia)

  Retenia is a free, offline, ad-supported flashcard and learning app for Android that requires no account. It ships with 70+ curated learning paths (765+ articles, ~716k words) across general knowledge, exam prep, languages and programming, and all reviews run on-device. Anki `.apkg` decks can be imported and exported.

  Retenia uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 5.4.1 (FSRS-6) with the default ML-optimized parameters and four ratings: Again, Hard, Good and Easy. An on-device optimizer fits the 21 weights to your own review history once you have about 20 spaced reviews, and accepts the result only if it beats the defaults; no review data leaves the device.

#### [Revu](https://revu.cards/)

  Revu is a local-first spaced repetition app for macOS built with SwiftUI. It features a Notion-inspired interface, Anki import (.apkg/.colpkg), study guides, exams, and workload forecasting.

  Revu uses [swift-fsrs](https://github.com/open-spaced-repetition/swift-fsrs).

#### [RivetCards](https://rivetcards.com/)

  RivetCards is a flashcard app for iPhone and iPad. It imports Anki .apkg decks, lets you draw rectangular image-occlusion masks with Apple Pencil, and keeps cards on the device with no account. Free for 100 cards you create; Pro is a one-time purchase.

  RivetCards uses a Swift port of [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 6.0.0 (FSRS-6) with 90% desired retention.

#### [Sona Flashcards](https://sona.study/)

  Sona is a flashcard app for the web, iPhone ([App Store](https://apps.apple.com/us/app/sona-flashcards/id6811309357)) and Android ([Google Play](https://play.google.com/store/apps/details?id=study.sona.app)), with one account across all three. It imports Anki `.apkg` decks with images and audio, has eight quiz modes that never change the review schedule, and works offline for downloaded decks. Closed source. FSRS review, quizzes, offline access and sync are free, with up to 10 decks of 50 cards; an optional Pro subscription raises the limits and adds AI card generation and an MCP server for connecting Claude or ChatGPT.

- Uses its own Ruby implementation of FSRS-6 with the 21 default parameters and 90% desired retention. No optimizer runs, so the weights aren't fitted to your review history.
- Four ratings: Again, Hard, Good and Easy. Same-day reviews use FSRS-6 short-term scheduling, and no interval fuzz is applied.
- Anki imports don't include review history or scheduling state, so FSRS starts from your first review in Sona.

#### [spacedrep](https://github.com/wpwilson10/spacedrep)

  A CLI and MCP server for spaced repetition with .apkg import/export. Designed for scripting and AI agent workflows, no GUI required. Available on [PyPI](https://pypi.org/project/spacedrep/).

  spacedrep uses [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs).

#### [StudyDaily](https://www.studydaily.app/en)

  StudyDaily is a flashcard app for iPhone, iPad, Mac, Android, Windows and the web, built around FSRS-6. It imports Anki `.apkg` and `.colpkg` files with scheduling state, FSRS memory (stability and difficulty), deck presets, review history and media, so imported cards keep their due dates instead of resetting to new, and exports back to `.apkg`, `.colpkg` or CSV. A [published round-trip test](https://www.studydaily.app/en/guides/anki-to-studydaily-migration-test) moves a deck built with Anki 26.9.3 into StudyDaily and back, and compares every card and review log entry. Study, import and export work offline without an account; optional Premium adds sync between devices.

- Uses the official Dart package [fsrs](https://github.com/open-spaced-repetition/dart-fsrs) with the 21 FSRS-6 parameters; the rating buttons show the next interval before you answer.
- Imported Anki presets keep their desired retention, learning steps and FSRS parameters.
- Fuzz is applied with a seed derived from each review event, so replaying the review log on another device lands on the same due dates.

#### [Terminus](https://terminus-cards.pages.dev/?tag=awesome-fsrs)

  Terminus is a flashcard app for iPhone and iPad that you review from a Lock Screen and Home Screen widget. Free on the [App Store](https://apps.apple.com/app/id6822216429), no account.

- FSRS-6 (a Swift port of py-fsrs v6.3.2) is the only scheduler, with the default parameters.
- A set can have a test date: reviews are capped at halfway to the test so the gaps shrink as it gets closer, and the app shows readiness as the set's average predicted recall.

#### [Terramentor](https://github.com/ValeraZSD/terramentor)

  Terramentor is a free, open-source (AGPL-3.0) AI tutor for Windows, macOS and Linux, also reachable from a phone's browser. The model you connect (a local one through Ollama, or a hosted one under your own key) writes a course, its flashcards included, from a goal or from your own PDFs, notes, web pages and YouTube videos; the app plans the course to your deadline and asks you to prove each topic in a mastery check. There is no account: the library is a local SQLite file. Anki `.apkg` decks can be imported and exported.

- FSRS-7 through [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 6.0 (`FSRS7Algorithm`), starting from the default 34-parameter vector.
- Desired retention is 90% by default and can be set per course (80, 85, 90 or 95%).
- An optimizer, run from the app, fits the parameters to your own review log (at least 100 day-level reviews). It uses ts-fsrs's own forward model, pulls the fit toward the defaults, and keeps it only when it beats the defaults on the last 20% of reviews by date.
- Anki imports bring their review history, so the fit can use reviews done in Anki.

#### [unwritten-textbook](https://github.com/shimo4228/unwritten-textbook)

  unwritten-textbook is a free, open-source (MIT) study system for fields that have no textbook. It is a GitHub template repository made of Markdown rules and small Python tools, run by an AI coding agent that supports scheduled runs, such as Claude Code. Each night the agent reads sources and writes the next lesson with its questions. In the morning the learner answers one question at a time. The unit that gets scheduled is a concept, and a due concept comes back as a question in a different scene.

- FSRS through [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs) 6.3.3 with the default parameters.
- Desired retention is 90%. Learning and relearning steps are turned off and fuzzing is disabled, so the same record always gives the same due dates.
- There is no stored card state. Every answer is appended to a per-concept event log (again, hard or good), and each night the due dates are recomputed by replaying the whole log.

#### [Wenguka (温故卡)](https://decks.stringzhao.life/)

  Wenguka is a free, ad-free, local-first flashcard app for iOS ([App Store](https://apps.apple.com/cn/app/id6825391869)), HarmonyOS ([AppGallery](https://appgallery.huawei.com/app/detail?id=com.stringzhao.flashcards)), and WeChat Mini Program (`温故卡`). No account is required: cards live in a local SQLite database with automatic local backup, and standard Anki `.apkg` / `.colpkg` decks can be imported (with images, audio, cloze deletions, and subdeck hierarchy) and exported back to `.apkg`. It also ships with 200 curated free decks (languages, exams, and general knowledge) with interactive web previews.

- Uses its own zero-dependency TypeScript implementation of FSRS-6 with the 21 default parameters, validated against [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) v5.4.2 within `1e-9` tolerance.
- Desired retention is fixed at 90% with day-granularity intervals; no per-user parameter optimizer or interval fuzz yet.
- Supports both 4-rating (Again, Hard, Good, Easy) and 2-rating review modes; existing review histories are migrated into FSRS memory states via history replay.

#### [Zugle Learning](https://zugle.com.br/)

  Zugle Learning is a web study app from Brazil, with the interface in Portuguese, English, Spanish, German and Japanese. Every card belongs to a note in your own library; notes can be written in the app or imported from Notion, a PDF or photos of pages. You write the cards yourself or approve ones that AI suggests from a note. Separately from the flashcards, AI can ask questions about your notes and grade your written answers. Closed source, account required. Reviewing flashcards is free and doesn't count toward any plan limit; AI features have daily limits, which paid monthly plans raise.

- Uses its own TypeScript implementation of FSRS-5 with the 19 default parameters and 90% desired retention. No optimizer runs, so the weights aren't fitted to your review history.
- After 30 reviews made at least a day after the previous one, a single personal factor (between 0.6 and 1.6), estimated from what you remembered, scales the intervals. Stability and difficulty still follow the default weights.
- Four ratings (Again, Hard, Good and Easy), each with its next interval shown before you choose. Same-day reviews use FSRS-5 short-term stability, fuzz is on, and intervals are capped at 365 days.
- There is no Anki import. Cards can be exported to a file that Anki imports, without review history.

### Note-taking

#### [Conspecto](https://conspecto.org/)

  Conspecto is a web study and note-taking app that turns PDFs, YouTube videos and EPUB books into structured study notes and learning paths, or lets you write notes directly with equations, drawings and interactive figures. Notes are split into the individual ideas ("points") they teach and reviewed with generated questions; you can also create inline flashcards from any passage. Manual flashcards and FSRS flashcard review are free with 10 AI credits ("Books") per month; optional Scholar and Laureate plans add 300 and 800 monthly credits.

  - Uses FSRS-6 via [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 5.4.2 with the 21 default parameters and no per-user optimizer.
  - Desired retention defaults to 90% and is configurable from 70% to 99%, with a maximum interval of 36,500 days.
  - Note review schedules each taught point independently (mapping graded answers: met to Good, partly met to Hard, missed to Again) and marks a note due when the mean predicted recall of its points reaches the desired retention, with separate rechecks for isolated missed points; inline flashcards use standard 4-button ratings (Again, Hard, Good, Easy).
  - Technical write-up on the per-point scheduler: [AI study notes with FSRS](https://conspecto.org/blog/ai-study-notes-with-fsrs).

#### [CuaderNote](https://cuadernote.com/)

  CuaderNote is a native notes and study app for Mac, iPhone and iPad. It combines a block editor, a PDF, EPUB and web article reader, and a freehand notebook with Apple Pencil support. Notes can be turned into flashcards, and highlights from PDFs and EPUBs go into the same review queue. Cards are stored on the device and sync through iCloud, so reviews work offline. The current version is free on the App Store, with no in-app purchases or subscriptions.

  - FSRS-6 with the default parameters and 90% desired retention. No optimizer runs in the app.
  - Uses its own Swift port of [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs), checked against py-fsrs's reference review vectors in its unit tests.

#### [Keepfold](https://github.com/alenissacsam-2/keepfold)

  Keepfold is a free, open-source (MIT) Windows 10 and 11 app, in beta, that keeps one memory for AI apps such as Claude, Cursor and Codex as plain Markdown notes in a folder you pick; the folder also opens as an Obsidian vault. Its optional study tools plan a daily review of the concepts you learn and run quizzes through Claude.

  - FSRS-6 via [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs) (the `fsrs` package, v6) with the default parameters. Desired retention is 90% for concepts with a test coming up and 85% otherwise. No optimizer runs.
  - Memory states are recomputed from an append-only review log every time, so cancelling a wrong grade recomputes everything.

#### [Logseq](https://logseq.com/)

  A privacy-first, open-source platform for knowledge management and collaboration. It focuses on privacy, longevity, and user control.

  Logseq uses [cljc-fsrs](https://github.com/open-spaced-repetition/cljc-fsrs) in its database version.

#### [MaskStudy](https://maskstudy.app/en/)

  MaskStudy is a native study app for iPad and iPhone that schedules the PDFs you already have instead of separate cards. You draw masks over the words, formulas or diagrams you want to memorize on a textbook, a handout or your own notebook page, tap a mask to check the answer, and each mask becomes its own FSRS item. Masks are tinted green, yellow or red by their current retrievability, so opening a page shows what is fading. Pages can also be printed with the masked parts as blanks. Syncs through iCloud with no account. Free on the [App Store](https://apps.apple.com/app/id6784281678) to edit and study up to four books; a subscription or one-time purchase removes the limit.

  - Uses its own Swift implementation of FSRS-5 with the 19 default parameters.
  - Three ratings (×, △, ○) map to Again, Hard and Good. New and lapsed masks go through short learning steps before FSRS takes over.
  - An on-device optimizer fits the parameters to your own review history, shows whether the fitted parameters predict your answers better, and lets you apply them or go back to the defaults.
  - Desired retention defaults to 90%.

#### [Mayinab](https://mayinab.com/)

  Mayinab is an offline-first, chat-style study and note-taking app for Web (PWA), Android ([Google Play](https://play.google.com/store/apps/details?id=com.hamasaki.mayinab)), Windows ([Microsoft Store](https://apps.microsoft.com/detail/9p24b4wksr2z)), and Linux (AppImage), backed by local SQLite. Each subject works like a chat thread supporting Markdown, LaTeX, flashcards, cloze deletions, image occlusion, freehand drawing, a wiki-link knowledge graph, and optional BYOK or local Ollama AI. All offline features and FSRS-5 scheduling are free with no account required; optional Mayinab Cloud sync includes 250 MB free, with paid Basic (5 GB) and Pro (50 GB) storage plans.

  - Uses its own pure-Dart implementation of FSRS-5 with the official 19 default parameters (`w0`–`w18`). No parameter optimizer runs in the app.
  - Configurable desired retention from 70% to 97% (default 90%) and configurable maximum interval (up to 36,500 days).
  - Four ratings (Again, Hard, Good, Easy); same-day reviews use FSRS-5 short-term stability (`w17`, `w18`), with no interval fuzz.
  - Anki `.apkg` import (legacy and Anki 23.10+ Zstandard/Protobuf) optionally preserves scheduling state — importing native Anki FSRS stability and difficulty directly when present, or inferring FSRS-5 parameters from SM-2 intervals and ease factor while keeping due dates intact, along with media and cloze deletions.

#### [Mena](https://apps.apple.com/app/id6801832470?pt=127899846&ct=awesomefsrs_mena)

  Mena is a visual note-taking app for iPhone, iPad and Mac. Notes, mind maps, PDFs, images and audio sit on an infinite canvas, and any board can become a flashcard deck. Cards can be drafted from notes on the device. Boards sync through the user's own iCloud, with no account. Free to download, with an optional Pro upgrade (monthly, yearly or lifetime).

  - FSRS-5 with the published default parameters and 90% requested retention. No optimizer runs in the app.
  - Uses its own Swift implementation of the FSRS-5 formulas.

#### [Obsidian](https://obsidian.md/)

  A personal notes, journaling, knowledge base, and project management application that allows the user to easily visualize relationships between information in graph form. Connect your notes via hyperlinks and install many community plugins made for Obsidian.

  - [obsidian-spaced-repetition-recall](https://github.com/open-spaced-repetition/obsidian-spaced-repetition-recall) is a modified version of obsidian-spaced-repetition and merging recall plugin to use seperate json data file. It uses FSRS-6.

  - [Decks](https://github.com/dscherdi/decks) turns the notes you already write into flashcards from headings, tables and highlights, with no card syntax. It uses FSRS-6 and can train the parameters on your review history on the device.

  - [HiNote](https://github.com/CatMuse/HiNote) is a powerful Obsidian extension that helps you add comments to highlighted notes, use AI for thinking, and FSRS-6 for memory.

  - [LearnKit](https://github.com/ctrlaltwill/LearnKit) helps you remember what you write. It brings flashcards, note review, tests, and AI-assisted study tools into Obsidian, so your vault becomes a place to learn, not just store information. It uses FSRS-6 for spaced repetition scheduling.

  - [True Recall](https://github.com/pieralukasz/true-recall) is an Anki-like spaced repetition system for Obsidian on desktop, iOS and Android, with local-first SQLite storage, free cross-device sync, Anki import (including review history) and export, AI card generation, and detailed analytics. It uses FSRS-6 via [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs).

#### [Org-srs](https://github.com/bohonghuang/org-srs)

  Org-srs is a feature-rich and extensible spaced repetition system integrated with Org-mode, letting you learn and review without leaving Emacs.

  - Keeps review data and configuration in Org files, making sync and version control straightforward.
  - Bundles FSRS with parameter tuning, advanced scheduling features, and optional caching for large collections.
  - Extensible via hooks with embeddable entries, rich item types, charts, and touchscreen-friendly controls.

#### [Org-fc](https://github.com/l3kn/org-fc)

  Org-fc brings spaced repetition to Org-mode through flexible flashcard templates.

  - Marks Org headlines as cards with cloze, list, and custom layouts.
  - Includes experimental FSRS-6 scheduling powered by a Python helper.
  - Provides guides, migration tools, and mailing lists to support long-term study workflows.

#### [Postgrad Study Engine](https://github.com/wysking/postgrad-study-engine)

  A local-first, Git-backed long-term learner memory and study engine designed for exam prep (built for China's postgraduate entrance exam / Kaoyan, usable for any structured curriculum) and AI tutor workflows (ChatGPT, Claude, Gemini). Stores append-only JSONL learning records, runs error-cause diagnosis and prerequisite-aware daily scheduling, and optionally bridges Google Drive/Gmail (Apps Script) and read-only AnkiWeb vocabulary telemetry. Free and open source (MIT for code, CC BY 4.0 for docs/schemas).

  - Optional FSRS-6 adapter via pinned [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs) 6.3.2 (`scripts/fsrs_adapter.py`) alongside the zero-dependency half-life baseline, with `enable_fuzzing=False`.
  - Requires explicit observed `1..4` ratings linked to atomic unassisted recall events (binary correctness is never silently mapped to Good/Easy) and complete intervening exposure history on every rated unit; computes inter-day retrievability and Brier score.
  - Supports optional `fsrs[optimizer]==6.3.2` parameter fitting (`optimize=True`), explicitly labeled `in_sample_not_validation`, and keeps adapter outputs isolated from silently overwriting the cross-subject prerequisite scheduler.

#### [RemNote](https://www.remnote.com/)

  Multiplatform note-taking application with a simple and streamlined process of creating flashcards. Has an active community with student-made materials for exam preparation. Available for offline and online usage.

  RemNote integrated FSRS-4.5 into its scheduling system in [release 1.16](https://feedback.remnote.com/changelog/remnote-1-16-ultimate-spaced-repetition).

#### [SiYuan](https://github.com/siyuan-note/siyuan)

  SiYuan is a privacy-first, self-hosted, open source personal knowledge management system, written in TypeScript and Golang. It supports fine-grained block-level reference and markdown WYSIWYG.

  SiYuan's uses FSRS-5: [riff](https://github.com/siyuan-note/riff)

#### [TiddlyWiki](https://github.com/TiddlyWiki/TiddlyWiki5)

  TiddlyWiki is a customizable single HTML file personal wiki for creating interlinked notes. Its open-source nature and plugin ecosystem make it adaptable for various uses, from project management to knowledge systems. With the FSRS plugin, TiddlyWiki can also be used as a flashcard app for learning and memorization.

  FSRS is available as a fork of the Tidme plugin for TiddlyWiki: [fsrs4tw](https://github.com/open-spaced-repetition/fsrs4tw)

#### [ZKMemo](https://zkmemo.com)

  ZKMemo is a free, offline-first note-taking and learning software that combines FSRS-based spaced repetition with incremental reading. It features a SuperMemo-like interface, tree-structured knowledge management, AI integration, and Zettelkasten linking.
  
  - ZKMemo integrates FSRS-6, implemented using the [srs-everything](https://github.com/jiangege/srs-everything).
  - [Getting Started](https://help.zkmemo.com/getting-started.html)

### Incremental Reading

#### [Bundle](https://bundle.ink/)

  Bundle is a read-later app for iPhone that helps you remember what you read. You save articles from any app or from Chrome and read them offline with highlights. At the end of each article, a quick check asks two to eight questions about it, depending on its length. The questions you keep become cards, and FSRS schedules them in a short daily review. An app for Android e-ink tablets like Boox uses the same account and cards. 14-day free trial on the [App Store](https://apps.apple.com/app/id6817279885), then a subscription.

- FSRS-6 is the only scheduler: a Swift port of [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs) 6.3.2, checked against py-fsrs's own test values in the unit tests. The Android app has a Kotlin port checked against the same values.
- Default parameters and 90% desired retention, with one 10-minute learning step and one 10-minute relearning step. No optimizer runs yet.
- Fuzz follows py-fsrs, so cards from the same article don't all come back on the same day.
- A free [FSRS simulator](https://bundle.ink/tools/fsrs) shows how the intervals grow with each answer.

#### [Foliole](https://github.com/campfirium/foliole)

Foliole is an approachable incremental reading app for making reading actually complete.

Open source, open data, local first.

Native incremental reading with integrated FSRS scheduling, powered by [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs).

#### [Kejue Study Toolbox](https://kejueai.cn)

[Kejue Study Toolbox](https://kejueai.cn) ([GitHub](https://github.com/SuperDaniel-cn/study-toolkit)) is a local-first AI PDF reader, academic reflow engine, and spaced repetition workspace for desktop (Windows 64-bit, Apple Silicon macOS) and self-hosted Linux Docker/NAS deployments, with mobile browser access via end-to-end encrypted (E2EE) QR pairing. It parses multi-column academic PDFs and complex LaTeX formulas into responsive single-column or synchronized bilingual views, offers inline AI Q&A with clickable line-level source citations, and generates source-linked active recall quizzes and daily study digests. Reading, local PDF reflow, BYO-API/local LLM Q&A, and FSRS flashcard review work 100% offline and are free on desktop and mobile; optional paid cloud services cover GPU-accelerated cloud PDF reflow (pay-per-book) and an encrypted remote reading relay (starting at ¥49/month). Currently features a Chinese UI with full support for English academic literature.

Uses FSRS-6 via the official Rust [`fsrs`](https://crates.io/crates/fsrs) crate (`fsrs-rs` 6.6.2) with the 21 default parameters (`FSRS::default()`, no per-user optimizer). The review log is the source of truth and intervals are replayed from it rather than stored on the card. Desired retention defaults to 90% and is configurable per library (70%–99%) in Review settings. Features four ratings (Again, Hard, Good, Easy), no interval fuzzing, and whole-day scheduling (minimum 1 day, no Anki-style same-day learning steps; same-day repeat ratings are logged with `delta_t = 0`). Every review card links directly back to its exact page and highlight in the source PDF.

#### [ModernBlog](https://github.com/XJTLUmedia/Modernblog)

ModernBlog embeds short quizzes in articles and links each answer to its source paragraph. It uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) to schedule each question in the reader's browser, rating missed answers Again and correct answers Good. Readers can revisit the article to practice due questions.

#### [Subraya](https://github.com/Dio77799/subraya)

  Subraya brings back a few of your book highlights every day. It imports Kindle's `My Clippings.txt`, the KOReader JSON export, Markdown and CSV, and runs offline on Android, Windows and Linux with no account. Free and open source (AGPL 3.0).

  - FSRS-6 via [dart-fsrs](https://github.com/open-spaced-repetition/dart-fsrs) 2.0.1 with the 21 default parameters, 90% desired retention and fuzz on. No optimizer runs yet.
  - No learning or relearning steps, so every answer schedules whole days. A highlight has no right answer, so the buttons are Again (Again), Keep (Good) and Less often (Easy); Discard takes it out of review.
  - A daily session of 5 to 15 highlights, due ones first, with at most 3 from one book when there are enough books.

### Specialized Flashcard

#### [AI Japanese Tutor](https://www.aijapanesetutor.org)

**AI Japanese Tutor** blends voice-based Japanese verb conjugation practice with SRS-powered flashcards for JLPT N5 - N1 grammar and vocabulary.

- It uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) to schedule reviews of JLPT N5 - N1 vocabulary and grammar flashcards.
- Speech-based JLPT grammar flashcard reviews: translate English prompts into Japanese aloud, applying grammar points in context while reinforcing memory through speech.
- [Speech-based Japanese verb conjugation practice](https://www.youtube.com/watch?v=6ehilb5dzyc) with instant feedback to strengthen active recall of verb forms and speaking confidence.

#### [Atheno](https://atheno.app/)
Atheno is a web app for learning vocabulary in many languages, with AI-assisted cards, pronunciation audio and free one-page grammar maps. Free plan available.
- Its own PHP implementation of FSRS-6, following py-fsrs v6.3.0, with the default parameters and 90% desired retention. FSRS-6 replaced SM-2 as Atheno's production scheduler in October 2026.

#### [BiliMind Desktop](https://github.com/Odilient/bilimind-desktop)

BiliMind Desktop is an open-source (AGPL-3.0) app that turns a folder of lecture slides, past exam papers or notes into a course: lessons, quizzes checked against the source files, a study plan and an Anki-importable deck. Each course's review schedule is dated back from the exam and exported as an `.ics` calendar; the course page shows what is due today and reschedules locally as you answer.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 5.4.2 with the default parameters (fuzz off, short-term steps on). One serialised FSRS state per item drives both the calendar export and the in-page "Due today" list.

#### [BrioVocab](https://briovocab.com)

BrioVocab is a French vocabulary app for CEFR A1–B2 learners, built around FSRS-6. It offers ready-made illustrated word sets for each level, plus the option to add your own words and phrases. Two study modes: Flip Cards (illustrated flashcards) and Super Coach (active recall exercises).

- FSRS-6 schedules reviews for every word; personalized parameters are recalculated from each learner's review history.
- Illustrated French vocabulary decks organized by CEFR level (A1, A2, B1, B2) — no deck building required.
- Suited for DELF A1–B2 prep and daily French vocabulary practice; an Anki alternative with pictures and ready-made French content.

Available on [App Store](https://apps.apple.com/app/id6793255945) and [Google Play](https://play.google.com/store/apps/details?id=com.briovocab.googleplay.app&referrer=awesome-fsrs).

#### [Calculus Daily](https://github.com/RicardoeeE/calculus-daily)

Calculus Daily is a free, open-source (MIT), offline practice app for derivatives, integrals, partial derivatives and ODEs. Every card is a parametric exercise family, so each review is a new variant; answers are checked symbolically with SymPy and graded from facts (correct or not, hints used, time, confidence) instead of self-assessment.

- Uses [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs) 6.3.2 with 90% desired retention.

#### [Chessbook](https://chessbook.com/)

  Mobile and web chess study application that combines multiple resources from YouTube, Lichess, ChessBase, and books to create a custom personal chess repertoire.

  Chessbook overhauled its spaced repetition system [using FSRS-4.5](https://x.com/chessbookcom/status/1805137108991946775).

#### [Ciguang (Word Atlas)](https://api.billswise.cn/app/en/)

Ciguang (Word Atlas) is a visual IELTS vocabulary learning app with 7,298 illustrated words, UK and US audio, example sentences, and an interactive word-family map across a free open-source web app ([GitHub](https://github.com/designfuchen/word-atlas), MIT code + CC BY 4.0 dataset) and a native iOS app in five UI languages (English, Japanese, Korean, Traditional Chinese, Simplified Chinese).

- Web uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 5.4.2 (FSRS-6) with default parameters, 90% default desired retention (configurable), short-term scheduling enabled (`1m`/`10m` learning steps, `10m` relearning step), and fuzz enabled.
- iOS uses a native Swift line-by-line port of `ts-fsrs` 5.4.2 verified against 25,000+ golden review steps generated by the web scheduler so cross-device review states stay identical.
- Four ratings (Again, Hard, Good, Easy), offline-capable review, and an exam-date pacer capped at 30 new words/day with a 7-day pre-exam review reserve.
- Free open-source web app; iOS app is free to download and try, with an optional Pro subscription (7-day free trial on the annual plan) or lifetime unlock.

Available on [App Store](https://apps.apple.com/app/id6827459612) and [Web](https://0xlei.tech/words/).

#### [Dasi](https://studiojin.dev/dasi/)

English vocabulary app for TOEIC, TOEFL and GRE with FSRS scheduling, ready-made exam packs and meanings in Korean, Japanese, Traditional Chinese and Spanish (iOS/Android).

#### [flangu](https://flangu.app/?utm_source=awesome-fsrs&utm_medium=listing)

  flangu is a flashcard app for language learners on iPhone and Android. You translate a word or phrase once, in any pair of 31 languages, and flangu builds the card: pronunciation, meanings and example sentences. Unlimited cards, translations and reviews are free with no ads; an optional Pro subscription adds images, a Personal Tutor, statistics and FSRS optimisation.

- Schedules reviews on the device with [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 5.2.3 (FSRS-6), so reviews work offline. Desired retention is 90% by default and can be set from 70% to 99% per deck; fuzz is on.
- Pro fits personal parameters on the server with the [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs) 6.3.0 optimizer once a learner has 512 inter-day reviews. It refits after the review count grows by 20% and keeps the new parameters only if they predict the learner's reviews better. [How flangu uses FSRS](https://flangu.app/docs/app-settings/fsrs-algorithm-settings/).

Available on the [App Store](https://apps.apple.com/app/id6804247495?pt=129244073&ct=awesome-fsrs&mt=8) and [Google Play](https://play.google.com/store/apps/details?id=app.flangu&referrer=utm_source%3Dawesome-fsrs).

#### [Fluent Lens](https://getfluentlens.com/?ref=fsrs)

A live English speaking coach for the phone browser and Even Realities G2 glasses. It listens while you talk, suggests a more natural way to say a sentence, and turns each of your own spoken mistakes into a flashcard.

- FSRS via [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 5.x, default parameters, desired retention 0.9, fuzz on, day-scale only (no learning steps).
- Making the same mistake again in conversation makes its card due at once and counts the repeat.
- Exports to Anki as CSV.
- Paid, closed source. 60 minutes free, no account.

#### [Fluentish](https://fluentish.co/)

Fluentish is a language-learning app for iPhone, iPad and Android, built to replace doomscrolling: an endless, adaptive feed of short exercises instead of lessons to finish. It has seven learning pairs: English to Spanish, Italian, French, German or Modern Standard Arabic, and Spanish or French to English.

- Uses its own Dart port of [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 4.7.1 (FSRS-5) with the default weights, 90% desired retention, short-term steps on and fuzz off, cross-validated against ts-fsrs output to 1e-6.
- No rating buttons: a wrong answer is `Again`, and a correct one is `Hard`, `Good` or `Easy` by response time, measured against that card's typical answer time and the learner's own speed.
- Reviews are mixed into the same feed as new words, so there is no separate review queue.

Available on [App Store](https://apps.apple.com/app/apple-store/id6795129722?pt=128972566&ct=awesome-fsrs&mt=8) and [Google Play](https://play.google.com/store/apps/details?id=co.fluentish.app&referrer=utm_source%3Dawesome-fsrs%26utm_medium%3Dlisting).

#### [GateTrack](https://github.com/UtsavMurudi/GateTrack)

  Free, open-source (MIT) local-first study planner for GATE exam preparation, available as a zero-install browser app ([gatetrack.pages.dev](https://gatetrack.pages.dev/)) and local desktop app. Includes an FSRS-6 spaced repetition queue with configurable desired retention (`85%–94%`), live next-interval previews, and an interactive forgetting curve, plus an adaptive timetable, PYQ tracker, Study Clock, and JSON backup/restore.

#### [Get Chunks](https://www.getchunks.app/)

Get Chunks is a free iPhone app for learning whole phrases (lexical chunks) instead of single words, in English, German, Spanish and French. You type a phrase and it fills in the translation and example sentences, or you start from a ready-made deck. Reviews mix flashcards with quizzes, gap-fills and sentence translation. No ads. Closed source.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 6.0.0 with 90% desired retention; fuzz and short-term steps are off. No optimizer runs, so the weights aren't fitted to your review history.

Available on the [App Store](https://apps.apple.com/app/id6784009636).

#### [Gnoseed](https://gnoseed.com)

  Gnoseed is a web flashcard app (installable as a PWA) for engineers studying DevOps, AI&LLM, Cloud, Security and certification topics. It has more than 6,600+ ready-made multiple-choice cards in 70+ decks, plus open-answer interview decks. Free; it works offline and without an account, and an optional Google sign-in syncs progress across devices.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) with the FSRS-6 default weights and 90% desired retention; no per-user optimizer runs. FSRS is the default for new installs, SM-2 is selectable behind the same adapter, and switching resets scheduling state.
- No rating buttons in multiple-choice mode: a wrong answer is `Again`, a correct one is `Easy`, `Good` or `Hard` by answer time (4 s and 10 s by default, longer for scenario decks). In recall mode the options are hidden and the learner grades themselves: "I knew it" is `Good`, "I didn't know" is `Again`.
- [How Gnoseed schedules with FSRS](https://gnoseed.com/algorithms/fsrs), with an interval calculator.

#### [Hanstella: HSK Vocabulary](https://words.iluming.tech/)

**Hanstella** is a free, no-signup Mandarin Chinese vocabulary atlas covering all 11,000 entries across the revised HSK 3.0 (Levels 1–9) syllabus, with 22,000 graded example sentences across 9 languages, 33,000 Mandarin audio clips, interactive stroke-order practice, and an offline HSK text level checker.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) (`^5.4.2`) for multi-facet spaced repetition scheduling independently across Listening, Character Reading, Pinyin IME input, and Writing practice tracks.
- Local-first storage on Web (PWA) and [iOS](https://apps.apple.com/app/id6841851488) with optional anonymous 8-character cross-device sync codes.

#### [Holdword](https://getholdword.com)

  Holdword is a Bible memory app for iPhone, iPad and Android. You type the first letter of each word of a verse while more words disappear each round, and then FSRS decides which verses are due each day. It works offline with no account. Free for up to 15 verses, then one payment with no subscription. Available on the [App Store](https://apps.apple.com/app/id6849422510) and [Google Play](https://play.google.com/store/apps/details?id=com.holdword.app).

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) on the device.

#### [HSRS](https://github.com/satchelspencer/hsrs) 

Intended for language learning, HSRS continuously refreshes card content using a system of parameterized grammar cards. Individual reviews of a card reschedule all sub-cards in the parameter tree using bayesian statistics to estimate the contributions of each. Changes to stability from FSRS are interpolated in retrievability-space according to their probability. 

Used to power [grsly](https://grsly.com/), a tool for learning Japanese grammar.

#### [Japanese Learning](https://japanese-learning.ch)

Japanese Learning is a web course for German speakers preparing for JLPT N5: lessons on kana, vocabulary, kanji and grammar, explained in German, with a spaced-repetition review queue.

- Uses [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs) (FSRS-6) to schedule reviews of kana, kanji, vocabulary and grammar cards (default parameters, 90% desired retention, fuzzing on).
- Vocabulary also has a separate German-to-Japanese production queue, with its own FSRS state per card.
- Undo of the last rating, daily limits for new cards and reviews, and a listening mode (audio first, text hidden).
- Currently free, no ads. Reviews need a free account. German interface only.

#### [Jiaci (AI加词)](https://jiaci.app)

**Jiaci** is an open-source web app for Chinese speakers learning English vocabulary: pick a built-in word list (IELTS, TOEFL, GRE, CET, academic and everyday-life lists) or import your own, study a daily queue of cards, and rate each one *know* / *fuzzy*.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) to schedule reviews (no learning steps, day-level scheduling); a word whose scheduled interval reaches a configurable threshold is marked mastered.
- Word entries (core meaning, senses, examples, collocations, word family, mnemonics, etymology) are pre-generated offline by an LLM and shared by all users; server-side neural TTS for words, examples and definitions.
- Chinese UI only. [Source on GitHub](https://github.com/leoon-hu/jiaci) (MIT; Next.js + PostgreSQL).

#### [Jolito](https://github.com/smolkaj/jolito)

  Jolito is a calm, beautifully crafted Spanish vocabulary and grammar app designed as the antidote to clunky "tax-software" flashcards and bloated freemium gamification. It offers a distraction-free, tactile study experience with high-fidelity Mexican Spanish audio, seamless cross-device cloud sync, and zero recurring subscriptions or ads (free on the web, one-time purchase on mobile).

- **Simplicity Above All:** Fast, clutter-free practice sessions with fluid gestures, keyboard-first navigation, and zero cognitive overhead.
- **FSRS Memory Engine:** Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) client-side to eliminate SM-2 ease decay on irregular grammar conjugations, with automatic bidirectional sibling burying.
- **Studio Audio & Spoken Recall:** High-fidelity neural pronunciation and speech evaluation, aggressively pre-cached for instant offline study.
- **Local-First & Multi-Device:** Instant cross-device cloud sync and lossless Anki `.apkg` imports, available on Web, iOS, and Android.

#### [KaChiKa](https://kachika.app/)

  KaChiKa is an AI-powered photo-to-flashcard app for language learners. Snap a photo of any object — a coffee cup, a cat, a street sign — and KaChiKa extracts the vocabulary, generates real-world example sentences, and schedules reviews using FSRS.

  Supports English, Japanese, French, Korean, Italian, Spanish, and Chinese. All photos are stored locally on device for privacy. Available on iOS, Android, and APK.

#### [Kaisho](https://kaisho.gruber.software)

Japanese kanji handwriting trainer for iPhone, iPad and Android. You write each kanji by hand and every stroke is graded as you draw it, stroke order included. Covers all 2,136 jōyō kanji plus more than 4,000 others, and can import kanji passed on WaniKani. Free for 80 kanji; Premium (monthly or yearly subscription) removes the limit and adds sync and a schedule fitted to your own reviews.

- Uses [fsrs-rs](https://github.com/open-spaced-repetition/fsrs-rs) to schedule reviews with FSRS-7.
- For Premium users, the server fits FSRS parameters to their own reviews once there are enough. Everyone else gets the default parameters.

#### [LangOrbit](https://langorbit.com)

LangOrbit is a web app for learning English or Spanish by reading real books: a translation beside the text, a tap on any word saves it, and the words you save come back in a short daily lesson.

- Own C# implementation of FSRS-6 (21 weights, learnable decay), checked against the py-fsrs 6.3.1 reference vectors with its default parameters; desired retention 0.9. Closed source.
- Words and phrases saved from reading are scheduled by FSRS. Review history is logged for a future per-user optimizer; there is none yet.

#### [Learn the Dao](https://learnthedao.com)

A free website for learning the Tao Te Ching by heart, one short phrase at a time, in James Legge's 1891 translation and others. You say or type a phrase from memory; a typed phrase is compared with the text word by word. No account is needed to start.

- Uses ts-fsrs to schedule each phrase, with 90% desired retention by default. There are no same-day steps, so the shortest gap is one day.

#### [LeetFlash](https://leetflash.com/)

  LeetFlash is a flashcard review app for review LeetCode algorithm questions. It leverages TS-FSRS for scheduling flashcards.

  The app consists of a Chrome extension, website for now. A mobile app is under development. It can automatically capture LeetCode question submissions and schedule your next review using an Anki-like experience. It supports both Leetcode and Leetcode China (力扣).

#### [Lexkite](https://lexkite.com/en/)

  Lexkite is a free web app (installable PWA) for learning English exam vocabulary for IELTS, TOEIC and TOEFL, with an interface in 15 languages. Reviews work offline and without an account. Decks can be exported to and imported from Anki `.apkg` files, optionally keeping each card's FSRS memory state.

  Lexkite uses its own JavaScript implementation of FSRS-5 (default parameters, adjustable desired retention 0.8–0.95).

#### [Lexpad](https://lexpad.app/features/smart-schedule)

  Lexpad is an AI vocabulary notebook for the words and phrases a learner meets, in any pair of 81 languages. The learner adds the words; AI writes each card (meanings, examples with translations, pronunciation, level). Words also come in from a browser extension (including clicking a word in YouTube subtitles), a Mac and Windows app, Kindle vocab.db and My Clippings, Anki `.apkg` and Quizlet exports, or ChatGPT and Claude through a remote MCP server.

- Five Leitner boxes are the default. The optional Smart schedule (Beta, chosen per notebook) is Lexpad's own implementation of FSRS-6 with the standard parameters, with desired retention 90% by default (80–97%).
- Personal tuning runs about once a month and is kept only if it predicts the learner's newest answers better.
- Two answer buttons, right or wrong. Smart schedule is free; Lexpad has a free plan and an optional Pro plan.

Available on the [web](https://app.lexpad.app), [Google Play](https://play.google.com/store/apps/details?id=app.lexpad.android), Mac and Windows ([Microsoft Store](https://apps.microsoft.com/detail/9NSFK2ZK6PFS)), and as an extension for Chrome, Edge and Firefox.

#### [LinGoat](https://lingoat.app/)

  LinGoat is an AI-powered language learning app that scores every word and grammar rule in every sentence you translate. Each item gets its own independent FSRS schedule, so reviews are driven by precise per-item recall data rather than sentence-level outcomes.

- Schedules word and grammar reviews using FSRS v6.
- Stacks multiple due or soon to be due review concepts into a single sentence to maximize useful reps per minute.
- Currently supports Spanish, with English and German coming soon. Free to get started. Supports learning Spanish from multiple languages.
- Available on web.

  LinGoat uses [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs) (FSRS-6) for scheduling.

#### [LingoDew](https://www.lingodew.com/?utm_source=awesome-fsrs&utm_medium=listing&utm_campaign=B1)

LingoDew teaches English and Japanese with real YouTube videos. Subtitles are aligned to the audio word by word; tapping a word shows its meaning and saves it with the sentence and a link back to that moment in the video, and saved words are reviewed with FSRS.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 5.4.1 with FSRS-6 default weights, 90% desired retention, no fuzz, and a single 1-minute learning and relearning step, on the server and in the browser.
- The Android and iOS app runs a hand-ported Dart copy of the same ts-fsrs code (including its 8-decimal rounding), checked against golden vectors, so replaying the same review log on any device or on the server gives an identical card state.
- A looked-up word becomes reviewable after a second lookup or after 2 days; grades are Forgot, Hard, Remembered and Easy.

Available on the [web](https://www.lingodew.com/?utm_source=awesome-fsrs&utm_medium=listing&utm_campaign=B1), [App Store](https://apps.apple.com/app/lingodew/id6806777009) and [Google Play](https://play.google.com/store/apps/details?id=com.lingodew.app). Every video plays free with no account; a paid Pro plan unlocks lookups and review across the whole library.

#### [Lockabulary](https://arturwitkowski.com/lockabulary/)

Lockabulary teaches European Portuguese, Spanish (Spain) and French vocabulary by interrupting you: every so often the Mac blurs the screen for a short quiz, and on iPhone the apps you pick stay locked until you answer. About 2,500 to 3,300 frequent words per language, with audio and example sentences.

- Native Swift implementation of FSRS-4.5 with default parameters and 90% desired retention, after a few same-day learning steps for new words.
- Two grades, again and good, taken from the answer itself, so there are no grading buttons. An answer picked from options moves stability half as far as a typed one.
- Interval fuzz is seeded by the card, so replaying the same answers on Mac and iPhone gives the same schedule.
- macOS 26 and iOS 26. Paid app with a 14-day free trial.

#### [MemPro](https://mempro.me)

  MemPro is a web app for learning programming with spaced repetition. Besides concept cards, it has code exercises: you write C++, Python, Rust, TypeScript or Zig in the browser, and a sandbox runs tests against your solution. You then rate how well you remembered the card.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) for FSRS-6 scheduling with the default weights and 90% desired retention, at day granularity (short-term steps off).
- All topics are free to study. With a subscription, you can create your own topics, decks and cards in an editor or through an MCP server for Claude Code and Cursor.

#### [Mipha](https://mipha.ai/)

  Mipha is a web app for learning English from real YouTube videos, with human-reviewed subtitles, a translation and explanations in the learner's native language (12 languages). Words saved while watching come back later as practice in their original sentences, and saved explanations as short quizzes.

- Uses [go-fsrs](https://github.com/open-spaced-repetition/go-fsrs) v4 with the default FSRS-6 parameters, 90% desired retention and short-term scheduling enabled.
- Only the first attempt at each question is graded, mapped to Again or Good; later corrections do not change the schedule.
- Word practice puts saved words back into their original subtitle sentences (fill-in-the-blank and word-form questions); explanation practice uses multiple-choice, fill-in-the-blank and listening questions.
- Watching, subtitles, translations and word lookups are free. FSRS-scheduled practice is part of the paid Pro plan.

#### [Misu](https://misu.io/)

  Misu is a language learning flashcard app for iPhone and Android. It offers ready-made decks covering 1,500 common words in ten languages, and creates custom flashcards from typed words or scanned text, with meanings, example sentences, artwork and audio. Includes a visual flashcard editor and offline reviews.

- Uses its own TypeScript implementation of FSRS-6, with memory-model formulas based on [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) and a parameter optimizer ported from [fsrs-rs](https://github.com/open-spaced-repetition/fsrs-rs).
- Schedules every flashcard with desired retention fixed at 90%.
- Automatically fits parameters to each learner's review history monthly, adopting new parameters only when they improve recall prediction.
- Reviews use two swipe responses: remembered (Good) or forgotten (Again).
- [How Misu uses FSRS](https://misu.io/guides/fsrs/).

#### [Nadaku](https://juw12.github.io/nadaku/)

  Nadaku is a free, open-source ([source](https://github.com/juw12/nadaku)) web app for Indonesian speakers learning Mandarin. It covers all 5,363 HSK 3.0 words (levels 1–6) with Indonesian and English glosses, and installs as a PWA that works offline.

- Its own JavaScript implementation of FSRS-4.5 with the default parameters and 90% desired retention.
- After 50 reviews it fits one personal stability multiplier to the learner's review history by maximum likelihood.

#### [Ordkort](https://ordkort.com)

  Ordkort is a free, open-source ([AGPL-3.0](https://github.com/silicq/ordkort)) web app for learning vocabulary in 60 languages. It offers ready word lists for 29 topics at CEFR levels A1–C1, written by AI and checked against dictionaries (the official ordbokene.no for Norwegian, Wiktionary for other languages), plus a learner's dictionary, a grammar book and a translator that explains every word. No account, no ads, no tracking: cards live in the browser, devices sync end-to-end encrypted, and it works offline as a PWA.

- Its own JavaScript implementation of FSRS-4.5 with the default weights and 90% desired retention.
- Six study modes (flip, multiple choice, typing, listening, gap fill, mixed); a right word in the wrong form counts as Hard.

#### [Polidict](https://polidict.com)

Polidict is a vocabulary app for the words and phrases a learner meets in real life. Words are saved from the phone, the web app, Chrome, Safari or Raycast (or from ChatGPT and Claude through a remote MCP server), and Polidict fills in meanings, translations, examples, pronunciation and an image.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 5.4.2 with FSRS-6 weights, 90% desired retention, no fuzz, learning steps of 1 and 10 minutes. The same scheduler runs on the backend and offline in the mobile app.
- Each meaning of a word has its own FSRS state per skill (reading, listening, writing, speaking), so a word can be stable to recognize but still due to spell or say. [How Polidict uses FSRS-6](https://polidict.com/en/blog/fsrs-v6).
- Imports Anki `.apkg` decks with their FSRS memory states, Memrise courses, CSV and text files.

Available on the [web](https://polidict.com), [App Store](https://apps.apple.com/app/polidict/id6758307938) and [Google Play](https://play.google.com/store/apps/details?id=com.polidict). Free plan with limits; paid Plus plan.

#### [RePoker](https://www.repokerpro.com/en)

  RePoker is a preflop trainer for No-Limit Texas Hold'em on iOS and Android. Players study complete 13x13 preflop range charts (opens, big-blind defense and 3-bet defense, including mixed strategies), then practice their own decisions in simulated hands. It is a study tool with no real-money play.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) v5 (FSRS-6 default weights, no per-user optimizer) with 90% desired retention, short-term steps and fuzz enabled, and a 365-day maximum interval.
- No rating buttons. In Learn (preflop range study), a correct answer within the time limit (7 seconds by default, adjustable per deck) is `Easy` unless the previous review was `Again` or `Hard`; any other correct answer is `Good`, and a wrong answer is `Again`. `Hard` is never produced.
- In Practice (simulated hands), grading has two levels and ignores time: getting the whole action line right is `Good`, anything else is `Again`.
- Progress is stored on device and core training works offline.
- Commercial app: free to download with a guided introduction; full training requires a subscription.

Available on [App Store](https://apps.apple.com/app/id6749474456) and [Google Play](https://play.google.com/store/apps/details?id=fun.codechat.poker.repoker).

#### [Rhythm Word](https://rhythmword.com)

  Rhythm Word is an iOS vocabulary learning app that helps users build and retain English vocabulary through AI-generated context sentences and spaced repetition.

  Rhythm Word implements FSRS-4.5 for intelligent review scheduling.

#### [Schwanki](https://schwankiapp.com/anki-alternative?ref=awesome-fsrs)

  Schwanki is a flashcard app for language learners, available as a native iPhone app (on the App Store since December 3, 2026), on Android, and on the web (installable PWA). Due cards appear in a full-screen swipe feed that stops when they run out. It imports Anki `.apkg` and `.colpkg` files with media; when the export includes scheduling, each card's FSRS state is rebuilt from its Anki review log, so imported cards keep their place in the schedule instead of resetting to new. For words that won't stick it can add an example sentence, a picture or native audio, and it can turn class notes, Google Docs and PDFs into cards. Decks, reviews and imports are free; AI pictures and audio use pay-as-you-go credits or your own API keys.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) 4.7 (FSRS-5) with the default parameters and fuzz. No optimizer runs in the app.
- On import, each card's FSRS state is rebuilt by replaying its Anki review log; cards exported without history get an estimate from their last interval.
- The import is a one-time transfer, not a sync with AnkiWeb. Suspended cards stay suspended.

Available on [App Store](https://apps.apple.com/us/app/schwanki-scroll-anki-vocab/id6829151082?ct=awesome-fsrs) and [Google Play](https://play.google.com/store/apps/details?id=io.lasalida.schwanki).

#### [Smort](https://getsmort.com)

  Smort is an iPhone app for language learners who understand more than they can say. You talk out loud with Smort, an AI conversation partner, keep the words you want from each chat as flashcards, and answer them out loud from memory. It also imports Anki `.apkg` decks, with the study progress it supports.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) (FSRS-6) on the device, through JavaScriptCore, at 90% desired retention by default.
- Each answer gets a grade, from Smort's answer check or from the learner, and the grade becomes the FSRS rating.
- Paid app (Smort Plus), with a 7-day free trial. iPhone, iOS 26.4 or later.

Available on [App Store](https://apps.apple.com/app/id6789021306).

#### [The Sentence Mage](https://chocobooyy.itch.io/sentence-mage)

  The Sentence Mage is a pixel art puzzle game that teaches Japanese sentences. You put word stones in a row, and the world does exactly what your sentence says. It starts from zero, with a few kana, and builds up to short sentences. Free, in the browser and for Windows, macOS, Linux and Android.

- Uses its own GDScript implementation of FSRS-6 with the 21 default parameters, checked against a reference test from [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs). No optimizer runs in the game.
- 90% desired retention, a 365-day maximum interval and no fuzz.
- No rating buttons. Only the first sentence you try in a scene counts: solving it is `Good`, or `Hard` if you needed help, and a sentence that breaks gives `Again` to the known word where it broke.
- Due words decide which review scenes come next.

#### [Unitorly](https://www.unitorly.com/en)

A study planner for learning with AI apps. Claude or ChatGPT teaches through Unitorly's MCP connector; Unitorly keeps the learner's record per competency and schedules every review.

- Scheduler: FSRS-5, for competencies and for flashcard decks
- Plans towards exam dates: material for an upcoming exam is pulled forward and reviewed before the date
- Closed source; public documentation: https://github.com/unitorly/unitorly-mcp
- Pricing: CHF 4.90 / EUR 4.90 / USD 5.90 per month, first month free

#### [VektaDeck](https://vektadeck.com/)

VektaDeck is a free browser-based active recall tool for architecture diagrams (AWS VPC, Kubernetes, TCP/TLS 1.3) and STEM/medical image occlusion with Anki `.apkg` import.
- Uses local-first FSRS-6 scheduling in the browser with Anki `.apkg` deck import and interactive SVG diagram fill-in-the-blank review.

#### [Verbamor](https://verbamor.com)

  Verbamor is an iOS app for people who take language lessons or have real conversations in a new language. It records the lesson, transcribes it, and turns the words and phrases you met into flashcards, each with a picture, an example sentence and audio. It covers Spanish, French, Italian, Portuguese and Russian.

- Uses [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) (FSRS-6) at 90% desired retention to schedule every card.
- A nightly job refits each learner's FSRS-6 parameters from their own review history once they have enough reviews, and keeps the new parameters only when they fit better.
- Cards come from your own lessons, plus a starter deck of about 650 common words in each language.
- Paid app, with a 7-day free trial on the annual plan. iPhone, iPad and Apple Watch.

Available on [App Store](https://apps.apple.com/app/id6789744088).

#### [Vocalibur](https://vocalibur.app/en/)

Vocalibur is an iPhone app for learning English vocabulary, from the most common word to the rarest: 30,000 ready-made cards ranked by frequency, each word in a sentence, for speakers of French, German, Spanish and Italian.

- Native Swift implementation of FSRS-6, tested against [py-fsrs](https://github.com/open-spaced-repetition/py-fsrs); 90% desired retention.
- Once a learner has enough reviews, the app fits FSRS-6 parameters to their own history on the device, and offers them when they predict better than the defaults.
- A word missed during a session comes back after about a dozen other cards.
- Free without an account or ads, optional Premium. iPhone, iOS 18 or later.

Available on [App Store](https://apps.apple.com/app/id6811388702).

#### [VocLock](https://littlelockstudio.app/)

VocLock asks you one word from the language you are learning each time you unlock your Android phone (at most once every ten minutes), with a full learning app around it. Ready-made courses of about 2,000 to 2,800 frequent words with example sentences: French, Spanish, Italian, Portuguese, Turkish, Russian, Japanese, Korean and Chinese for English and German speakers, plus English and German.

- Native Kotlin Multiplatform implementation of FSRS-4.5 with default parameters and 90% desired retention; intervals are capped at 365 days.
- The grade comes from the answer itself (again or good); learners can also mark a word easy or hard. Only the first answer on a due day counts, since the lock screen may ask the same word several times a day.
- New words take one short step (next day) before the model takes over.
- Free with ads; optional Pro subscription. Available on [Google Play](https://play.google.com/store/apps/details?id=com.voclock&referrer=awesome-fsrs); an iPhone version is in development.

#### [Word2Sentence](https://github.com/ArabidopsisDev/Word2Sentence)

Word2Sentence is a local-first Windows desktop app for learning vocabulary through sentence production. AI generates multilingual writing scenarios, provides inline feedback and post-answer usage cards, and automatically evaluates target-word recall without self-rating buttons.

- Uses a deterministic C# FSRS-6 scheduler validated against `py-fsrs 6.3.1`, with 90% desired retention.
- Supports English and Simplified Chinese UI, configurable target and explanation languages, and local JSON storage.

#### [WordVault](https://aerolith.org/wordvault/)

  WordVault is a word study app for Scrabble/Boggle/other word games. It [uses the Go FSRS library](https://github.com/open-spaced-repetition/go-fsrs) for scheduling words, which show up as scrambled letters for the user to solve. This should hopefully be significally more efficient than the Leitner cardbox system previously in use in some word study apps.

  See [announcement blog post](https://cesardelsolar.com/posts/2024-10-13-wordvault/).

## Related

### Algorithm

#### FSRS

- Math:
  - [The Algorithm · open-spaced-repetition/awesome-fsrs Wiki](https://github.com/open-spaced-repetition/awesome-fsrs/wiki/The-Algorithm)
- Dataset:
  - [open-spaced-repetition/anki-revlogs-10k · Datasets at Hugging Face](https://huggingface.co/datasets/open-spaced-repetition/anki-revlogs-10k) (latest)
  - [open-spaced-repetition/FSRS-Anki-20k · Datasets at Hugging Face](https://huggingface.co/datasets/open-spaced-repetition/FSRS-Anki-20k) (deprecated)
- Benchmark: [open-spaced-repetition/srs-benchmark: A benchmark for spaced repetition schedulers/algorithms (github.com)](https://github.com/open-spaced-repetition/srs-benchmark)
- FSRS Explained with Code: [Implementing FSRS in 100 Lines](https://borretti.me/article/implementing-fsrs-in-100-lines)

#### MaiMemo

- Code:
  - [maimemo/SSP-MMC: A Stochastic Shortest Path Algorithm for Optimizing Spaced Repetition Scheduling](https://github.com/maimemo/SSP-MMC)
  - [maimemo/SSP-MMC-Plus: Optimizing Spaced Repetition Schedule by Capturing the Dynamics of Memory](https://github.com/maimemo/SSP-MMC-Plus)
- Paper: 
  - [A Stochastic Shortest Path Algorithm for Optimizing Spaced Repetition Scheduling - Proceedings of the 28th ACM SIGKDD Conference on Knowledge Discovery and Data Mining](https://dl.acm.org/doi/10.1145/3534678.3539081?cid=99660547150) [[中文版](https://memodocs.maimemo.com/docs/2022_KDD)]
  - [Optimizing Spaced Repetition Schedule by Capturing the Dynamics of Memory - IEEE Journals & Magazine - IEEE Xplore](https://ieeexplore.ieee.org/document/10059206) [[中文版](https://memodocs.maimemo.com/docs/2023_TKDE)]
- Dataset: [MaiMemo's Open-Source Memory Behavior Dataset for Spaced Repetition](https://doi.org/10.7910/DVN/VAGUL0) [[中文介绍](https://memodocs.maimemo.com/docs/dataset)]
- Science popularization video:
  - [【墨墨科普】为了搞懂艾宾浩斯记忆法的虚假与真相，我回到了 1885 年……_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1yF411s7SN/)
  - [【墨墨科普】降维打击！别用艾宾浩斯记忆法了，试试这个吧！_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1mL4y1P7bh/)
  - [【墨墨科普】几个公式，拯救你的记忆。_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1Xe4y1t7Mi/)
- Wiki: [墨墨百科](https://memodocs.maimemo.com/docs/algorithm-intro)

#### HLR

  An algorithm made particularly for second language acquisition. The HLR model marries psycholinguistic theory with modern machine learning techniques, estimating the "half-life" of words (and potentially any other item or fact) in a student's long-term memory.

- GitHub repository: [duolingo/halflife-regression](https://github.com/duolingo/halflife-regression)
- Paper: [A Trainable Spaced Repetition Model for Language Learning](https://github.com/duolingo/halflife-regression/blob/master/settles.acl16.pdf)

#### DASH

- Paper: [Probabilistic Models of Student Learning and Forgetting Public Deposited](https://scholar.colorado.edu/concern/graduate_thesis_or_dissertations/zp38wc97m)
- Paper: [Memory Models for Spaced Repetition Systems](https://www.politesi.polimi.it/retrieve/b39227dd-0963-40f2-a44b-624f205cb224/2022_4_Randazzo_01.pdf)

#### ACT-R

- Paper: [An ACT-R Model of the Spacing Effect](http://act-r.psy.cmu.edu/wordpress/wp-content/themes/ACT-R/workshops/2003/proceedings/46.pdf)

#### SuperMemo

  SuperMemo was the first software that used computer-based spaced repetition algorithms and pioneered the usage of machine learning to personalize each user's learning schedule.

- SM-0: [The birthday of spaced repetition: July 31, 1985](https://supermemo.guru/wiki/The_birthday_of_spaced_repetition:_July_31,_1985)
- SM-2: [Application of a computer to improve the results obtained in working with SuperMemo method](https://super-memory.com/english/ol/sm2.htm)
- SM-5: [First fast-converging spaced repetition algorithm: Algorithm SM-5](https://supermemo.guru/wiki/First_fast-converging_spaced_repetition_algorithm:_Algorithm_SM-5)
- SM-17: [Algorithm SM-17](https://supermemo.guru/wiki/Algorithm_SM-17)

#### Leitner System

  Leitner sytem sorts flashcard into groups according to how well the learner knows each one in Leitner's learning box. The learners try to recall the answer written on a flashcard. If they succeed, the card is sent to the next box. If they fail, the card is sent back to the first box. In each successive box, the amount of time before the learner is required to revisit the cards increases. (More: [Wikipedia](https://en.wikipedia.org/wiki/Leitner_system))

