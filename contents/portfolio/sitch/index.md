---
title: Sitch
description: AI matchmaking app — owned end-to-end delivery of user-to-user chat, the LLM matchmaker chatbot (core intro flow), and onboarding across Flutter and Django.
date: 2025-08-01
template: portfolio
technologies: ["Flutter", "Dart", "Python", "PostgreSQL", "Android", "Apple"]
image: ./thumbnail.png
---

[row]
[col]
![image](./hero.png)

[Sitch](https://download.joinsitch.com/) is a premium AI matchmaking and dating app (live in NYC, SF, LA, Chicago, and Austin). Built in Flutter with a Django / Python backend (`uc_plat_core`). I owned several of the product's highest-leverage surfaces end to end — client through API.

Screenshots below are from the pre-redesign app (as featured in [Business Insider, April 2025](https://www.businessinsider.com/ai-dating-app-sitch-raised-two-million-match-singles-2025-4)).

[/col]
[/row]

**What I owned**

- **User-to-user chat** — after mutual interest, the matchmaker adds both people to a group chat, intros them, then steps out.
- **LLM matchmaker chatbot** — the main user loop for match intros: talking with your matchmaker (chat or voice), reviewing profile cards, and turning natural-language feedback into better setups.
- **Onboarding** — getting-to-know-you questions that capture preferences, values, and non-negotiables used by the matchmaking system.

[row]
[col]
![image](./onboarding.png)

Onboarding / preference capture via the matchmaker thread — continue in chat or switch to a phone call.

[/col]
[col]
![image](./intro.png)

Match intro: curated profile card inline in the LLM conversation, with yes/no feedback.

[/col]
[/row]

[row]
[col]
![image](./user_chat.png)

User-to-user chat after both people say yes — matchmaker intros the pair, then leaves.

[/col]
[col]
![image](./matchmaker.png)

Matchmaker thread after a voice call: preference updates, mutual yes card, and handoff into chat.

[/col]
[/row]

Stack: Flutter / Dart on iOS & Android, Django + PostgreSQL on the backend, with LLM integration powering the matchmaker experience.

[App Store](https://apps.apple.com/us/app/sitch-matchmaking-and-dating/id6478976426) · [Download](https://download.joinsitch.com/) · [Business Insider](https://www.businessinsider.com/ai-dating-app-sitch-raised-two-million-match-singles-2025-4)
