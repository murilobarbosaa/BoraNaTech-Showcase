<a href="https://www.boranatech.com.br"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.webp"><img src="assets/banner-light.webp" width="100%" alt="Bora na Tech: the AI platform for building a career in tech"></picture></a>

<p align="center">
  <a href="https://www.boranatech.com.br"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-live-dark.webp"><img src="assets/button-live-light.webp" height="44" alt="Open the live product"></picture></a>
  <a href="https://www.linkedin.com/in/murilocardoso-dev"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-in-dark.webp"><img src="assets/button-in-light.webp" height="44" alt="LinkedIn"></picture></a>
  <a href="mailto:murilobarbosa2811@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-mail-dark.webp"><img src="assets/button-mail-light.webp" height="44" alt="E-mail me"></picture></a>
</p>

**Bora na Tech** is a Brazilian career platform for people getting into tech and people already in it who want the next step. It puts learning roadmaps, AI reviews of resume, LinkedIn and GitHub, mock interviews and a matched job feed in one place, with a free plan and a paid one.

It runs in production with real users, real payments and real incidents. The source code is private and stays private, so this repository shows what the product does and how it is built. **In an interview, I can give a live demo and talk through the architecture, the trade-offs and the decisions behind it.**

<table>
  <tr>
    <td align="center"><b>15,900+</b><br>sign-ups</td>
    <td align="center"><b>36</b><br>learning roadmaps</td>
    <td align="center"><b>5,000+</b><br>commits</td>
    <td align="center"><b>26,000+</b><br>automated test cases</td>
    <td align="center"><b>290+</b><br>database migrations</td>
  </tr>
</table>

<sub>Sign-ups as shown on the live home page, other numbers measured in the codebase, December 2026.</sub>

**Jump to:** [Product tour](#product-tour) · [AI engineering](#ai-engineering) · [Architecture](#architecture) · [Decisions worth asking about](#decisions-worth-asking-about) · [Quality and delivery](#quality-and-delivery) · [My role](#my-role) · [Stack](#stack)

## Product tour

The product is in Portuguese. Screens below are the real interface filled with demo data, and they follow your GitHub theme: switch between light and dark to see both.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/home-dark.webp"><img src="assets/home-light.webp" width="100%" alt="Signed-in home with study streak, achievements, roadmap progress and next goal"></picture>

**A home that knows where you stopped.** Study streak, roadmap progress, goals, GitHub activity and the latest scores, with one clear next step.

<table>
<tr>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/linkedin-dark.webp"><img src="assets/linkedin-light.webp" width="100%" alt="LinkedIn review with a score of 90 out of 100 and a breakdown by section"></picture>

**LinkedIn review**<br>
Upload the profile PDF, get a score you can trace to each section, and copy the rewritten text straight into LinkedIn.

</td>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/interview-dark.webp"><img src="assets/interview-light.webp" width="100%" alt="Mock interview in English with written feedback on the answer"></picture>

**Mock interviews**<br>
Paste a job post and practice in Portuguese or English, typing or speaking. Every answer gets feedback before the next question.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/agent-dark.webp"><img src="assets/agent-light.webp" width="100%" alt="AI agent answering with the user roadmap progress and GitHub score"></picture>

**AI agent**<br>
Maguinho, the house cat, reads your progress, scores and plan through tools, then says what to do next and links to the right page.

</td>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/trail-dark.webp"><img src="assets/trail-light.webp" width="100%" alt="Back-end roadmap drawn as a map with completed stages"></picture>

**Learning roadmaps**<br>
36 step-by-step roadmaps for areas, languages and tools, with progress tracking, final exams and certificates anyone can verify.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-dark.webp"><img src="assets/github-light.webp" width="100%" alt="GitHub review with a score of 79 out of 100 and nine criteria"></picture>

**GitHub review**<br>
Reads the public profile or a repository, scores it against a checklist and explains how to fix each gap.

</td>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/jobs-dark.webp"><img src="assets/jobs-light.webp" width="100%" alt="Job feed with matched openings and the reasons for each match"></picture>

**Matched jobs**<br>
Jobs pulled from several sources, ranked by how close they are to the user's profile, with the reasons shown on each card.

</td>
</tr>
</table>

Also in the product: AI resume builder and review, AI-generated roadmaps, career plan with a weekly check-in, AI validation of portfolio projects, salary data, tech comparison, 500+ curated courses and 260+ project ideas.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/mobile-dark.webp"><img src="assets/mobile-light.webp" width="100%" alt="Four mobile screens: home, roadmap, LinkedIn review and mock interview"></picture>

## AI engineering

The hard part of AI career tools is trust. A model that invents a metric on someone's profile does real damage. So in the reviews, code sets the grade, and in the LinkedIn review the generated text is also checked against the source before the user sees it.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ai-pipeline-dark.webp"><img src="assets/ai-pipeline-light.webp" width="100%" alt="Pipeline: read the PDF in the browser, score with rules, let the model explain and rewrite, verify the claims in code, deliver text ready to paste"></picture>

- **Code grades, the model explains.** Scores come from pure functions and a checklist the user can see. The model receives those results as facts and cannot change them.
- **Grounding is checked in code.** Numbers and technologies in the text to paste are compared with the original profile. What has no source is removed, or sent back once for a rewrite with the reason attached.
- **One gateway for every model call.** A single routing table sets provider (Claude or OpenAI), model, reasoning effort and token ceiling for each of 20 tools. Moving a tool to another model is a configuration change.
- **Automatic fallback.** If the main provider refuses calls at the account level, requests are replayed on the second one and the team gets a single alert.
- **An agent with 11 tools.** Tool-calling loop with a hard iteration limit, streaming over SSE, and tools filtered on the server by the user's plan.
- **Semantic job matching.** Embeddings in Postgres with pgvector and an HNSW index, combined with explainable reasons such as shared skills and level.
- **Cost under control.** Daily quotas are reserved atomically before each call. Tokens, cache reads and cost are recorded per tool.
- **Evals that separate polish from substance.** What can be computed is computed. A model judge only scores what needs reading, and a generic but well-written roadmap has to score low on personalization.

## Architecture

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.webp"><img src="assets/architecture-light.webp" width="100%" alt="Architecture: React web app on Vercel, Express API on Railway, Supabase and Redis for data, plus AI, payment and service providers"></picture>

## Decisions worth asking about

| Problem | What I did |
| --- | --- |
| Card payments and Pix (Brazil's instant payment) live in different gateways | One `PaymentProvider` interface for Stripe and Asaas, a shared ledger, and scheduled jobs that reconcile what webhooks miss |
| A failed plan check could hand out paid access, or block a paying user without anyone noticing | Access checks fail closed on the server, and "error", "loading" and "empty" are three separate states, never collapsed into one |
| A single-page app is slow to show content on cheap phones | 165 public routes are prerendered at build time with inlined critical CSS, and the live app replaces the static page in one step |
| Front end and API deploy at different speeds, so versions overlap for a few minutes | API fields are renamed with expand and contract, and tests cover the overlap window |
| Several features being built in parallel on one repository | Isolated git worktrees and a release train that merges ready branches and ships them in one validated push |

## Quality and delivery

- **2,300+ test files** across client, server and shared code, run in full before anything reaches production.
- **TypeScript with no `any`**, and validation schemas shared between the browser and the API.
- **CI rebuilds the database from zero**, applying every migration to a throwaway Postgres and comparing the result with the production catalog.
- **AI-assisted development with guardrails.** I work with Claude Code every day. Commit and push hooks, repository rules and scoped tasks keep the output reviewable.
- **Observability**: Sentry for errors, PostHog for product analytics, logged scheduled jobs and health endpoints that report the running commit.

## My role

**Founding Engineer.** I own the engineering end to end: architecture, database, API, front end, AI features, payments, infrastructure and releases.

I build it with **Ana Júlia Moura**, co-founder and CEO, who leads the business, content and brand, and who also designed and shipped parts of the interface.

## Stack

| Layer | Technologies |
| --- | --- |
| Front end | React 19, TypeScript, Vite, Tailwind CSS v4, Framer Motion, Radix UI |
| Back end | Node.js, Express, BullMQ, Redis, Zod, Server-Sent Events |
| Data | PostgreSQL (Supabase), pgvector, row level security, pg_cron |
| AI | Anthropic Claude, OpenAI, embeddings, speech to text, structured outputs, tool calling |
| Payments | Stripe, Asaas (Pix) |
| Infrastructure | Vercel, Railway, GitHub Actions, Sentry, PostHog, Resend |

---

<p align="center">
  <b>Want a live demo, or the story behind one of these decisions?</b><br>
  <a href="https://www.linkedin.com/in/murilocardoso-dev">LinkedIn</a> · <a href="mailto:murilobarbosa2811@gmail.com">murilobarbosa2811@gmail.com</a> · <a href="https://www.boranatech.com.br">boranatech.com.br</a>
</p>

<sub>Bora na Tech is a product of Bora Ecosystem LTDA. Product name, screens and content are not licensed for reuse.</sub>
