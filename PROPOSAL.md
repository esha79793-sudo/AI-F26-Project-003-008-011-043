# Project Title

# Smart Electricity Saver Agent

## Team

| Name | Roll Number | GitHub Username |
|---|---|---|
| Laiba Faiz | 25017119-003 | https://github.com/husnainfiaz7193-png |
| Isfah | 25017119-008 |https://github.com/esha79793-sudo |
| Sawera Nadeem | 25017119-011 |https://github.com/choudrysawera4-web |
| Amina Yaqoob | 25017119-043 |https://github.com/amina-284 |

## Idea

**One sentence:** The Smart Electricity Saver Agent helps users monitor their electricity consumption, estimate electricity costs, and receive suggestions to reduce electricity usage.
**Who uses it and why:** This agent is useful for households, students, and small offices that want to reduce their electricity bills. Many people do not know which appliances consume the most electricity or how much they cost to operate. This agent makes it easier to understand electricity usage and find ways to save energy.

## Agent Design

**What it perceives (input):** [Where does it get information? A website, files, an API, the user?]

**How it decides:** [Rules, calculations, a model, a search? Be specific.]

**What it does (output / action):** [What does it produce or change?]

### Diagram

<!-- Replace this starter with your own flowchart (steps and decisions). One clear flowchart is enough. -->

```mermaid
flowchart TD
    A["User starts the agent"] --> B["Perceive: fetch data from website / API / files"]
    B --> C{"Decide: condition or rule?"}
    C -- "Yes" --> D["Act: take action A"]
    C -- "No" --> E["Act: take action B"]
    D --> F["Show / save result"]
    E --> F
```

## Tools and Libraries

| Need              | What we will use                        |
| ----------------- | --------------------------------------- |
| [Getting data]    | [e.g. requests, BeautifulSoup]          |
| [Processing]      | [e.g. Pandas, NumPy]                    |
| [Decision making] | [e.g. rules, a local model, OpenRouter] |
| [Output]          | [e.g. terminal, a file, Pygame window]  |

**How to run it:** [The exact commands someone would type after cloning, for example `pip install -r requirements.txt` then `python main.py`.]

## Constraints Check

- [ ] Runs from a Python script on a local computer
- [ ] Does not use n8n, Zapier, GitHub Actions or a hosting service
- [ ] Setup steps will be in the README and `requirements.txt` is included
- [ ] No API keys are committed (`.env` is in `.gitignore`, `.env.example` is included)
- [ ] Can be shown working in about five minutes

## Plan

| Milestone | Goal                                              | Owner    |
| --------- | ------------------------------------------------- | -------- |
| 1         | [Smallest version that runs end to end]           | [Name]   |
| 2         | [Main feature]                                    | [Name]   |
| 3         | [Second feature or polish]                        | [Name]   |
| 4         | [README, testing on a fresh clone, demo practice] | Everyone |

## Risks

| What could go wrong                     | What we will do about it                      |
| --------------------------------------- | --------------------------------------------- |
| [e.g. the website changes or blocks us] | [e.g. save sample pages locally to demo from] |
| [e.g. we run out of time]               | [e.g. we will cut feature X first]            |
