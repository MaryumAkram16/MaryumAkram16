# Hi, I'm Maryum Akram

## AI Engineer building reliable ML and LLM systems

I build production-oriented AI systems from **model evaluation to deployment**. My work combines classical machine learning, structured document intelligence, LLM workflows, voice agents, live-data pipelines, and full-stack product engineering.

I care about the parts that make AI useful in the real world: **evaluation, security, bounded fallbacks, observability, cost, and maintainable APIs**.

Based in Lahore, Pakistan. Open to AI Engineer, Applied AI Engineer, ML Engineer, and AI Product Engineer opportunities.

**Portfolio:** [maryumakram.vercel.app](https://maryumakram.vercel.app/)

## Flagship projects

| Project | What it demonstrates | Evidence |
|---|---|---|
| [Receipt Extractor](https://github.com/MaryumAkram16/receipt-extractor) | Reliable document-intelligence API with strict schemas, provider abstraction, repair limits, human-review routing, background jobs, idempotency, alerts, SQLite, and PDF reports | 8/8 hand-labelled evaluation cases; prompt-injection test; token, cost, duration, and retry logging |
| [Resume Screener](https://github.com/MaryumAkram16/Resume-Screener) | Classical ML pipeline using TF-IDF, Logistic Regression, similarity features, and Gradient Boosting, deployed through Streamlit | 68.0% category accuracy; final suitability model MAE 8.69 and R² 0.814; 2,484 training resumes |
| [RoshanAI](https://github.com/MaryumAkram16/RoshanAI) | Live job-market ingestion, skill-gap analysis, proposal generation, salary guidance, and production security work | 3 independent users; live JSearch/Google Jobs workflow; Gap Score honestly documented as an unbenchmarked estimate |
| [MediLens](https://github.com/MaryumAkram16/medilens) | Voice-based hospital intake, appointment actions, complaint routing, and admin operations | Scripted booking, cancellation, and rescheduling flows; professor-tested live link |
| [SkillSync AI](https://github.com/MaryumAkram16/Skillsync-AI) | Career discovery product with assessment, market radar, parser, mentor recommendations, authentication, rate limiting, and audit logging | 9 real users; 94/94 CI tests; 12 adversarial security payloads |

## Engineering principles

- **Evaluate behavior, not screenshots:** define the task contract, test normal and ambiguous inputs, compare baselines, and document limitations.
- **Treat security as a product feature:** validate input, keep provider keys server-side, rate-limit public endpoints, and record suspicious behavior.
- **Fail safely instead of guessing:** use strict schemas, bounded retries, review states, quarantine paths, and explicit uncertainty.
- **Make decisions observable:** record model and prompt versions, token usage, duration, retry state, outcome, and error category without leaking private content.
- **Design for cost and latency:** use asynchronous jobs, persistence, bounded retries, caching where appropriate, and smaller models when they are sufficient.

## Technical toolkit

**ML and NLP:** Python, scikit-learn, TF-IDF, Logistic Regression, Gradient Boosting, sentence-transformers, pandas, NumPy

**AI systems:** OpenAI, Gemini, Retell AI, structured outputs, prompt validation, repair loops, retrieval and live-data workflows

**Backend and data:** FastAPI, Node.js, REST APIs, Supabase, Firebase, SQLite, PostgreSQL, background jobs, scheduled tasks

**Frontend and delivery:** React, Vite, Streamlit, GitHub Pages, Vercel, Cloud Run, GitHub Actions, CI/CD

## How I work

I prefer small, testable system boundaries over opaque AI demos. Every project starts with a clear input/output contract, includes a path for model failure, and ends with a reproducible evaluation or operational proof. I am especially interested in building AI products that connect models to reliable data, useful interfaces, and measurable outcomes.

## Explore my portfolio

- [Portfolio](https://maryumakram.vercel.app/)
- [Work and case studies](https://maryumakram.vercel.app/work)
- [AI Engineering Principles](https://maryumakram.vercel.app/principles)
- [LinkedIn](https://www.linkedin.com/in/maryumakram/)

## Currently improving

I am expanding labeled evaluations for recommendation quality, improving reproducibility and MLOps practices, and turning more project-level metrics into repeatable benchmarks.
