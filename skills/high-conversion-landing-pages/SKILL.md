---
name: high-conversion-landing-pages
description: Plan and build lead-generation landing pages with conversion-focused content, analytics, SEO, AEO, GEO, and optional local SEO. Use when the user asks to create, scaffold, or improve a marketing landing page, lead-gen page, campaign page, or service page.
---

# High-Conversion Landing Pages

Use this skill to create focused landing pages that make the offer clear, earn trust, and make the next step easy. Never promise a conversion rate, search ranking, indexing, or AI citation; design for measurable improvement and validate with real data.

## Before implementation

1. Inspect repository `AGENTS.md`, stack, dependencies, design system, current routes, forms, analytics, and deployment setup. Preserve existing local work.
2. Identify the audience, offer, conversion action, traffic source, geography, proof available, and lead destination (CRM, API, email, WhatsApp, or other). Infer from existing project context where possible; ask only for missing facts that change the result.
3. For non-trivial creative work, follow `superpowers:brainstorming`: inspect prior art, establish the intended experience and approach, then get design approval before implementation. For a short, fully specified change, proceed directly.
4. Reuse the current stack. For a new Next.js project, follow `nextjs-project-bootstrap`; use pnpm and the standard preinstall guard. Read current framework/library documentation through Context7 when using library-specific APIs.
5. Follow the shared `frontend-architecture`, `typescript-conventions`, `ui-a11y-mobile-first`, `form-rhf-zod`, and `git-commit-workflow` skills when relevant. The commit skill applies only when the user explicitly asks for a commit.

## Conversion strategy

- Give each page one primary audience, offer, and conversion action. Keep secondary navigation and competing CTAs limited.
- Make the first screen state who the offer is for, the problem or desired outcome, why this provider is credible, and a specific next step.
- Structure sections to answer buyer questions in order: offer and outcome; benefits; evidence; how it works; objections/FAQ; conversion prompt. Adapt the sequence to the audience and traffic source.
- Place clear CTAs at natural decision points. On mobile, keep important actions easy to reach without obscuring content.
- Reduce form friction: request only information needed for follow-up, label fields, explain what happens after submission, show validation and success/error states, and protect against duplicate submissions.
- If WhatsApp is the conversion destination, generate a prefilled message with relevant context; ensure links work on mobile and desktop. If a form starts a WhatsApp conversation, validate fields before constructing the link and provide a usable fallback.
- Use only verified testimonials, metrics, credentials, client logos, scarcity, guarantees, and claims. Mark sample content clearly and never present fabricated proof as real.
- Track meaningful events such as primary CTA click, valid form submission, WhatsApp handoff, and qualified lead where available. Avoid duplicate firing and respect applicable consent/privacy requirements.

## SEO, AEO, GEO, and local discovery

- Treat SEO/AEO/GEO as discoverability and answerability practices, not separate ranking hacks. Write useful, specific, people-first content that states the entity, service, audience, geography (when true), and evidence clearly.
- Set a descriptive page title, unique meta description, canonical URL, language, Open Graph/Twitter metadata, and representative social image. Use a real production `metadataBase`; do not ship placeholder domains or verification tokens.
- Use one descriptive H1, logical heading hierarchy, crawlable text, descriptive links, semantic HTML, and meaningful image alt text. Keep essential claims out of images.
- Provide `robots.txt` and sitemap entries for public canonical routes. Exclude private, duplicate, staging, and noindex routes as appropriate.
- Add JSON-LD only for an accurate entity/type supported by visible page content. Escape serialized data safely. Do not add ratings, reviews, offers, addresses, or FAQ markup that is not truthful and eligible. Structured data does not guarantee rich results.
- Use FAQ content to answer real prospect questions directly. Do not add FAQ schema with the expectation of a ranking boost.
- Local SEO is optional and evidence-based: publish only genuine service areas, office locations, contact details, and business attributes. Keep the website consistent with eligible public business profiles; never invent a location or service radius.
- Optimize images, fonts, and third-party scripts; use responsive image delivery, stable dimensions, and minimal client-side JavaScript. Check mobile usability and Core Web Vitals in the target deployment.

## Reusable page modules

Compose only modules that support the offer and available evidence; do not force every page into a fixed long template:

- Hero with promise, audience, proof cue, and primary CTA
- Benefits, services, process, comparison, or qualification
- Case studies, testimonials, credentials, metrics, or partner logos (verified only)
- Product/service cards, pricing, property listings, or portfolio (when relevant)
- Local service area or location details (when true)
- FAQ, lead form, WhatsApp handoff, final CTA, and concise footer
- Consent-aware analytics and conversion events

Example: a premium real-estate broker page may include the broker's real CRECI and experience, buying/selling/investment services, verified property cards with location and attributes, client testimonials with permission, service areas, and a WhatsApp CTA or short inquiry form. Treat the supplied Carla Mendes/Camila Andrade images as visual/content-structure references only: names, CRECI, client counts, transaction values, satisfaction scores, properties, locations, and testimonials shown there are illustrative and must not be copied as factual claims.

## Architecture and quality

- Keep route files focused on metadata and composition. Separate content/configuration from presentational modules where it improves reuse; avoid both giant page components and abstraction for its own sake.
- Default to server-rendered/static content. Add client behavior only for interactions that need it.
- Use accessible semantic controls, keyboard support, visible focus, sufficient contrast, labeled inputs, and mobile-first layouts with comfortable touch targets.
- Keep content editable in one obvious place when a page is mostly static. Use a CMS only when the project has an actual editorial workflow requirement.
- Add tests when requested or when required by repository instructions; follow the project's coverage standard. Do not claim tests, analytics, schema, or production URLs were verified unless they were.
- Do not commit or push unless explicitly requested. When asked to commit, use scoped Conventional Commits through `git-commit-workflow` and stage only intended files.

## Completion

Summarize the implemented page structure, conversion destination and tracking, SEO/local-search setup, verification performed, and any real business information still required before publishing. Clearly identify placeholder content that must be replaced.
