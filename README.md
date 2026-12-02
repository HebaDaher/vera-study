# VERA: Graduation Project

**VERA: A Verifiable, Human-Confirmed Platform for Reproducible AI-Assisted Research Data Analysis**

Graduation project, Canadian University Dubai, 2026–2027 (four-person team)

## The problem

When a researcher asks an AI assistant to analyse data, the AI quietly makes many decisions the researcher never sees: which rows to keep, how to handle missing values, which statistical test to use, and which failed assumption to ignore. Run it again and those hidden decisions can change, and so can the result.

## The idea

VERA keeps the researcher in control and makes every analysis checkable:

- **Written rules, not guesses.** A rule engine decides which statistical methods are allowed for the declared study design.
- **Gates that block.** A failed assumption blocks a method (for example, ANOVA blocked and Kruskal–Wallis admitted). An override is allowed only when the policy permits it, and it is always justified.
- **Human confirmation.** Every consequential choice is confirmed by the researcher before it is applied.
- **A re-executable analysis record.** The output is a locked, JSON-Schema-validated record with PROV-O provenance that an independent verifier can re-run.
- **AI with limits.** The language model may only draft the study declaration, suggest qualitative codes and explain results that have already been verified.

## My role

**Heba Daher, Project Lead:** system design, software architecture and UML. Responsible for the methodology, prototype, architecture and front end.

## What is in this repository

| Path | What it is |
|---|---|
| [`index.html`](index.html) | Interactive, animated study tool covering the whole project |
| [`prototype/`](prototype/index.html) | Clickable HCI prototype of VERA's full workflow |
| [`prototype-v2/`](prototype-v2/index.html) | Five-screen web UI prototype aligned with the research walkthrough |

## Study tool

Interactive, animated study tool for the project. It covers the problem and pilot study, the literature and research gap, a comparison with competing tools, the solution and the limits placed on the LLM, the Scrum-based methodology and its gates, the high-level architecture, all UML diagrams (use case, activity A/B, sequence, component, class, state machine), a prototype walkthrough, the team and timeline, and examiner Q&A with flashcards and a quiz.

**Open it:** https://hebadaher.github.io/vera-study/

## Interactive prototype (demo)

Clickable HCI prototype of VERA's full workflow — upload, study declaration (AI draft + confirmation), declaration-vs-data check, data preparation, Rule Engine & Assumption Gate (ANOVA blocked, Kruskal–Wallis admissible), override, guided question, confirmation gate, results with a downloadable JSON analysis record, qualitative coding demo, Verifier and Administrator views. Single HTML file, mocked data, all logic simulated in the browser.

**Open it:** https://hebadaher.github.io/vera-study/prototype/

## Web UI prototype v2 (walkthrough-aligned)

Five-screen researcher workflow for a before/after training study, aligned with the VERA research walkthrough: upload and describe (AI draft must be confirmed), confirm the study design, method checks against rules R01–R08 (Paired t-test, Welch's t-test, Linear regression, Use the eligible method), approve and run, results with a downloadable decision record and verifier replay. Includes a synthetic missing-exam sensitivity demo. Single HTML file; AI draft and backend are simulated and labelled.

**Open it:** https://hebadaher.github.io/vera-study/prototype-v2/

## Links

- **Repository:** https://github.com/HebaDaher/vera-study
- **Live demo:** https://hebadaher.github.io/vera-study/
- **Prototype:** https://hebadaher.github.io/vera-study/prototype/
- **Prototype v2:** https://hebadaher.github.io/vera-study/prototype-v2/
- **Author:** [Heba Daher](https://github.com/HebaDaher) · Computer Science, Canadian University Dubai

## More projects by Heba

- [Meal Planner & Ingredient Checker](https://github.com/HebaDaher/meal-planner): HCI project: allergen and sugar checking for real packaged food, with usability tracking
- [Square POS Sales](https://github.com/HebaDaher/square-pos-showcase): multi-shop sales and expense platform on Square, with live sync, MFA, an audit trail and 200+ tests
- [SheetSender](https://github.com/HebaDaher/sheetsender): hosted web app that sends consented customers email or WhatsApp messages from one Excel file per shop
- [AI Medicine Recommender](https://github.com/HebaDaher/-ai-searching-for-medicine-part2-): Prolog knowledge base + Flask: ranks medicines by how many symptoms they match
- [Independent Set](https://github.com/HebaDaher/independentset): NP-completeness proof and greedy vs brute-force visualizer
- [0/1 Knapsack Visualizer](https://github.com/HebaDaher/01knapsack): animated dynamic-programming table, traceback and greedy counterexample
- [HCI Study Tool](https://github.com/HebaDaher/hci-study): interactive lessons on business-function analysis and screen design
- [File Transfer Application](https://github.com/HebaDaher/file-transfer-application): TCP client/server for uploading, downloading and listing files
- [Configurable FSM in VHDL](https://github.com/raafehmd/BCS-307-Digital-Systems-Project) (team project, BCS 307 Digital Systems): ROM-driven finite-state-machine core with four controllers. I worked on the vending-machine controller and its testbench, the traffic-light testbench and the configuration ROM
- [StreamVault](https://github.com/HebaDaher/StreamVault) (team project, Database course, Spring 2026): streaming and analytics web app with Java Servlets/JSP, MySQL and MongoDB. Original repository by Sara Ammar
