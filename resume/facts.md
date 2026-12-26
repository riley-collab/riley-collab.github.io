# Resume fact bank

Everything Riley has confirmed and that can go on a resume. Tailored resumes may reword, reorder, cut or combine these facts, but must never add a claim, number, tool or title that isn't here. If a job needs something that isn't here, ask Riley.

## Contact
(647) 469-0777 • riley.morris@alumni.utoronto.ca • linkedin.com/in/riley1morris • riley-collab.github.io • github.com/riley-collab
Based in Toronto, Canada. Authorized to work in Canada.

## Experience

### Software Engineer | Avanade (Microsoft Fabric UX) | May 2025 - Present
- Led development of several features on Microsoft Fabric UX
- Shipped 5 new React features to the Microsoft Fabric UX project, reaching 19,000+ users, and resolved complex defects
- Drove features end to end with designers, PMs and external dev teams, managing dependencies across 6 teams
- Mentored and led interns and new hires
- Built an AI agent with GitHub Copilot coding agent to autonomously resolve low-effort incidents
- Embedded GitHub Copilot into developer and non-developer workflows, automating 3 weekly tests and saving ~4 hours of work per week
- Owned on-call duties across feature switch deployments, incident triage and production error log monitoring

### Software Engineer | Flock (Contract) | Jan 2025 - Apr 2025
- Developed a referral management platform using React, Tailwind and ShadCN, with a customizable and embeddable referral component
- Built and secured scalable backend APIs with NestJS and Supabase, enabling real-time analytics, third-party integrations and automated reward payouts
- Tested with Jest and Playwright

### Software Engineer | Sanofi (AI Center of Excellence) | Oct 2022 - Dec 2024
- Designed and built a GenAI application (React, Node.js) to generate Clinical Study Reports (CSR), expediting drug-to-market timelines by 90%
- Led a refactor of front-end codebases onto an in-house component library ("Elements"), reducing development time by 20% and improving maintainability
- Developed a full stack feature (React, Python, FastAPI) enabling data scientists and ML engineers to rapidly develop and deploy AI models and applications at scale
- Built an internal search application for 10,000+ employees across structured and unstructured data; improved search recall by 15% with an Elasticsearch DisMax query without relevancy loss
- Mentored and led interns

### Software Engineer Intern | Nference | Jan 2022 - Apr 2022
- Built a React search interface integrating NLP to identify medications in biomedical papers
- Built a trie-based data structure giving sub-millisecond queries over 1 million+ entries

### Market Analyst Intern | TMX Group - Equity and Derivatives Trading Products | May 2021 - Aug 2021
- Provided quantitative and strategic support in product design to foster the growth of TMX products
- Developed data-driven insights to optimize client interactions with Equity Trading products
- Assessed new opportunities for TMX to leverage equities trading and enterprise capabilities

### Research Analyst Intern | Virtu Financial (Global Transaction Cost Analysis) | May 2019 - May 2020
- Analyzed trading data for 90 institutional clients to identify trends and patterns in trade execution performance
- Developed analytics reports and presentations on client-specific algorithmic performance
- Automated and streamlined reporting, cutting the analytics team's production time by 50%
- Assisted in acquiring 20+ new clients through sales and marketing events

## Projects

### itsRevTime | Founder & engineer | itsrevtime.com (live)
Stack: TypeScript, Next.js, Claude API, Resend, GitHub Actions, Vercel
- Free weekly car-industry newsletter, built end to end
- Pipeline pulls stories from RSS feeds, Google News and Reddit, dedupes and ranks them, and has Claude draft the issue as email-ready HTML
- Claude only references stories by id, so links come from fetched data and can't be hallucinated
- Next.js landing page with double opt-in signups
- A scheduled GitHub Action drafts each week's issue as a Resend broadcast and emails a preview; a person approves before sending

### AI Food-Label Compliance Platform | Contributor
Always use this generic name. Riley has not approved using the product's real name.
Stack: TypeScript, NestJS, React Router, Supabase, Stripe, Nx, Claude & Gemini
- AI-assisted platform taking Canadian and US food & beverage brands from recipe to a compliant, print-ready label (nutrition facts, label design, automated regulatory findings reviewed by a human)
- Evaluated and reworked the LLM prompts behind the AI label-compliance checks, measuring accuracy, speed and cost: halved check time and cost with accuracy unchanged (verified by running labels repeatedly on different examples with the old vs new prompts)
- Built pay-as-you-go billing: Stripe Checkout credit packs priced in CAD, signed webhooks proxied to a private API, checks that refuse to sell or credit a purchase in the wrong currency
- Built the team compliance review workflow: comments on findings, a "pass as is" decision, and label sign-off that automatically clears whenever the label changes

### Older projects (use only if relevant)
- RecipeAi: AI recipe generator (React, TypeScript, Vite)
- NIH Chest X-ray Classifier: deep learning classifier on the NIH dataset
- Relationship Management Library: vanilla JS library for modelling relationships between nodes, visualized with the Canvas API
- Web-based navigation UI and routing algorithm (Dijkstra)

## Education
Bachelor of Applied Science, Electrical & Computer Engineering, University of Toronto, June 2022
Minor in Business; Leadership & Communications Certificates

## Skills
Frontend: TypeScript, JavaScript, React, Next.js, React Router, Tailwind CSS, Material-UI, Shadcn, Redux Toolkit, React Query, Jotai, HTML & CSS
Backend & data: Node.js, NestJS, Python, FastAPI, REST, SQL, Supabase (Postgres), Prisma, Elasticsearch, Stripe, Snowflake
Cloud, infra & testing: AWS, Terraform, Kubernetes, Vercel, GitHub Actions, Nx, Jest, Playwright
AI & LLMs: Claude API, Gemini, LLM pipelines, AI agents, MCP, GitHub Copilot (agent mode & coding agent), Cursor
