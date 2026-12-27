# Agam Alon · Portfolio

Personal site of **Agam Alon**, a Computer Science and Mathematics student at Tel Aviv University who builds AI products, full stack web apps, security tools and automations.

Live at [agamalonn.github.io](https://agamalonn.github.io/)

## Flagship: Fenncie

**[Fenncie](https://fenncie.app)** (co-founder, product and engineering): a Hebrew first, multi tenant platform for appointment businesses. Each business gets its own booking site, and the owner gets one app for the calendar, clients, payments and WhatsApp reminders. Built with Next.js 16, React 19, TypeScript, Supabase (PostgreSQL with row level security), Tailwind CSS 4 and Vercel. Highlights: database level protection against double booking, an append only money ledger, an availability engine, an outbox for WhatsApp automations and an installable PWA.

Screens and clips live in `assets/fenncie`. They use sample data, except the owner app screenshot, which comes from a real tutoring business with client names and income blurred. The full case study is at [`/fenncie/`](https://agamalonn.github.io/fenncie/): the architecture, 114 database migrations week by week, what broke and the roadmap.

Right after the opening there are three short Fenncie ads in Hebrew, in `assets/reels`. They play with sound on click and load only then.

## Engineering case studies

[`/engineering/`](https://agamalonn.github.io/engineering/) tells four stories, each with the problem, the reproduction, the root cause, the options, the decision and the test results: preventing double bookings under concurrent requests (with a live simulation), a PostgreSQL call that takes 98% less time, Hebrew intent classification with fine tuned Transformers, and a reliability lab with fault injection and a restore drill. Every fix carries its real status: live, in release or research.

## Featured work

- **[Lemma](https://agamalonn.github.io/lemma/)** (private): a personal study library with an AI tutor. A book-like PDF and Markdown reader, an iPad handwriting notebook, exam and assignment boards, and a learning mode that sends Claude a question with the surrounding pages. Fully static, Git as the database, zero monthly cost. Screenshots in `assets/lemma`.
- **ExamDNA** (private): reads a Logic exam question and returns its structured DNA (topic, skill, question family, answer type, difficulty), validated against a course vocabulary and scored against a hand labeled gold set.
- **Stealth startup** (private): a two sided app with server side AI match scoring, user verification, Stripe plans and Supabase. Details after launch.
- [StudyOS](https://github.com/agamalonn/studyos): a calm study command center for exam season, with study suggestions, a PDF reader with page notes and Claude explanations in Hebrew or English.
- [AlgoMentor AI](https://github.com/agamalonn/algomentor-ai): a coding interview coach with an AI interviewer, a hint ladder, code review and a final scorecard.
- [SkillProof](https://github.com/agamalonn/SkillProof): realistic GitHub missions for junior developers, with pull request proof and a portfolio style workspace.

## More projects

- [Pathfinder Scanner](https://github.com/agamalonn/pathfinder-scanner): network service discovery and attack surface reporting.
- [Web Security Case Study](https://github.com/agamalonn/Web-Security-Analysis-Case-Study): an anonymized, responsible security review of a live web platform.
- [SVM Kernel Comparison](https://github.com/agamalonn/svm-kernel-comparison): how SVM kernels shape decision boundaries on concentric rings.
- **CreditLens** (private): credit risk model monitoring with out of time validation, calibration, drift tracking and a model card.
- [SymNMF Clustering](https://github.com/agamalonn/symnmf-clustering): a Software Project course pair project, clustering with symmetric NMF in C and Python.
- [Clipboard Translator](https://github.com/agamalonn/translator-app): instant English to Hebrew translation with speech and a saved word list.
- [MindMirror](https://github.com/agamalonn/Mind_mirror.py): an AI journaling companion and a study in prompt design.
- [Pink Flashcards](https://github.com/agamalonn/pink-flashcard-game): a vocabulary game with sound and progress tracking.

## How it's built

- One `index.html` with hand written HTML, CSS and vanilla JavaScript
- Self hosted fonts (Instrument Serif, Geist, Geist Mono) in `assets/fonts`
- Scroll reveals, a word by word statement, parallax, project previews on hover and animated product mockups, all respecting `prefers-reduced-motion`
- A Fenncie section with real product screens, a draggable gallery with a lightbox, and clips that only play while on screen
- Three case study pages, `fenncie/`, `lemma/` and `engineering/`, with a sticky table of contents, an architecture diagram, an accessible migrations chart and expandable incident write ups
- A share image (`assets/og.jpg`) with Fenncie, Person structured data, a sitemap, `robots.txt` and a matching `404.html`
- No build step, hosted on GitHub Pages

To preview locally, open `index.html` in a browser.

## Contact

- Email: agamalon@mail.tau.ac.il
- LinkedIn: [agam-alon](https://www.linkedin.com/in/agam-alon-7652123bb)
- GitHub: [agamalonn](https://github.com/agamalonn)

© 2026 Agam Alon
