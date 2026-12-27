# Zhitong Liu

Software engineer at TJX. I build backend systems and applied machine learning projects.

[LinkedIn](https://www.linkedin.com/in/zhitong-liu)

## Work

**TJX Companies**, Software Engineer (2025 to present), previously Software Engineering Intern (2024)

- Cut admin cart search in the order management system from 3.0s to 1.5s, working across SQL, C#, and WPF.
- Wrote 25+ unit tests for the incident workflow used by stores and distribution centers.
- Built 50+ SQL stored procedures for a NetSuite migration as an intern.
- Won the TJX Innovator Award (4 of 49 selected).

**[Athens](https://www.athenslabs.ai)**, an AI learning platform for universities (private code)

- Added question type choice and written-answer feedback to AI practice exams.
- Gave every failed AI run a clear reason and a next step for the student.
- Reduced database round trips when students ask questions.

## Projects

### [Headcount](https://github.com/jaminatore/head-count)

Classroom attendance using QR codes that change every few seconds, so an old screenshot stops working. It runs as several API servers sharing one Redis store. Atomic Redis scripts make sure each student is counted once and only one server rotates each code. Built with Aidan Cuccaro.

`Python` `FastAPI` `Redis` `PostgreSQL` `Docker` `Prometheus` `Grafana`

### [Human or AI?](https://github.com/jaminatore/human-or-ai-submissions/tree/main/submissions/team-35)

A classifier that predicts whether a passage was written by a person or an AI, built by a team of three for a Cornell Tech Kaggle competition. It combines nine models, including n-gram language models and gradient-boosted trees, and scored 0.986 AUROC on the public leaderboard.

`Python` `scikit-learn` `LightGBM` `CatBoost` `XGBoost`

## UMass Amherst projects

- [Memory allocator](https://github.com/jaminatore/low-level-memory-allocator): `malloc` and `free` from scratch in C++, using `mmap` and a free list that merges adjacent blocks.
- [Banking system](https://github.com/jaminatore/banking-system): a multithreaded C++ ledger with a lock per account, taken in a fixed order to prevent deadlock.
- [Reliable transfer](https://github.com/jaminatore/reliable-transfer-simulator): a stop-and-wait protocol in Python that delivers a file intact over a channel that drops, corrupts, and delays packets.
