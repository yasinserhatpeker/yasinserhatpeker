### Hi, I'm Yasin Serhat Peker 👋

I'm a Full Stack Software Engineer who builds web applications end to end, from REST APIs, data models and access control to the user interfaces that bring them together.

Recently, I've built an AI-powered observability platform for microservices (**SentinelAI**), a crypto and currency portfolio tracker with live market data (**CurrencyTracker**), and a Chrome extension for organizing prompts across ChatGPT, Claude and Gemini (**PromptStudio**).

- 🌱 Interested in system design, software architecture and building great user experiences.

### Featured Projects

#### 🛰️ [SentinelAI](https://github.com/yasinserhatpeker/sentinel-AI)
An observability and anomaly detection platform for microservices.
- Collects HTTP, database, runtime and queue telemetry over **OpenTelemetry** and builds five-minute feature windows.
- Detects anomalies with static thresholds, a Median-MAD baseline and per-service **Isolation Forest** models, detecting 90% of 430 unseen fault cases (F1 0.88) on the RCAEval benchmark.
- Groups related anomalies across services into incidents with a timeline, evidence and nearby releases.
- Generates evidence-based root cause suggestions with **OpenAI** and **Gemini**.
- Multi-project accounts with ingestion keys, a bilingual **Vue 3** dashboard and a fault injection lab to measure detection quality.

`Python` `Django REST Framework` `Celery` `Redis` `PostgreSQL` `Vue 3` `scikit-learn` `OpenTelemetry` `Docker` `GitHub Actions`

#### 💱 [CurrencyTracker API](https://github.com/yasinserhatpeker/CurrencyTracker-API)
A REST API for tracking crypto and fiat currency portfolios.
- Portfolios, buy/sell transactions and portfolio summaries valued with live prices from **CoinGecko** and **Frankfurter**.
- Resilient HTTP clients with **Polly** retry, exponential backoff and circuit breaker policies.
- JWT and refresh token authentication, Google sign-in, email verification and password reset flows.
- **Clean Architecture** with separate Domain, Application, Infrastructure and API layers.
- Request validation with FluentValidation and structured logging with Serilog and Seq.

`C#` `ASP.NET Core 8` `Entity Framework Core` `PostgreSQL` `AutoMapper` `FluentValidation` `Polly` `Serilog` `Docker`

#### ✍️ [PromptStudio](https://github.com/yasinserhatpeker/PromptStudio-UI)
A Chrome extension to save, organize and reuse prompts directly inside ChatGPT, Claude and Gemini.
- Content script that brings PromptStudio into chatgpt.com, claude.ai and gemini.google.com.
- Save prompts in one click and organize them into collections and categories, with a searchable dashboard.
- Prompts are stored by its own [ASP.NET Core 9 API](https://github.com/yasinserhatpeker/PromptStudio-API) with JWT and refresh token authentication.

`React` `TypeScript` `Zustand` `Tailwind CSS` `Chrome Extension (MV3)` `C#` `ASP.NET Core 9` `PostgreSQL`

### Tech Stack

- **Languages:** Python, C#, SQL, JavaScript, TypeScript
- **Backend:** Django REST Framework, Celery, ASP.NET Core, Entity Framework Core
- **Frontend:** Vue 3, React
- **Data:** PostgreSQL, Microsoft SQL Server, Redis
- **Tools:** Git, Docker, GitHub Actions, GitLab CI/CD, pytest, OpenTelemetry

### Contact

[LinkedIn](https://www.linkedin.com/in/yasinserhatpeker/)
