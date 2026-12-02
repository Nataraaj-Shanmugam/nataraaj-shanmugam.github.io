# Portfolio concepts: content and sources

This file lists every fact, project, skill and claim the three concepts use, where each one comes
from, and what still needs your confirmation. All three concepts use exactly these facts. If a line
is not here, it should not be on a concept page.

Last checked: 1 December 2026.

## Source keys

| Key | Source | Version read |
|---|---|---|
| `USER` | Facts you gave in the brief for this round | 1 Dec 2026 |
| `SITE` | This repository, branch `V3_DesignRevamp` (`data/*.json`, `index.html`) | commit `2cfdb19` |
| `TS` | github.com/Nataraaj-Shanmugam/TestSnapper (README, CHANGELOG, DEVELOPER_GUIDE, `release/store-assets/STORE_LISTING.md`, CI workflow, git log) | `master` @ `e7e6d3a`, 28 Nov 2026 |
| `ST` | github.com/Nataraaj-Shanmugam/SpliceTap (README, FINDINGS.md, PARITY.md, manifest, git log) | `master` @ `6ae2dd4`, 10 Oct 2026 |
| `CC` | github.com/Nataraaj-Shanmugam/cURL-to-Code-Convertor-FrontEnd, `master` (same code as production) | `master` @ `e5ea08b`, 1 Jan 2026 |
| `CC3` | Same repo, branch `release/3.0` (pre-release, not in production) | `141f113`, 28 Nov 2026 |
| `VERCEL` | Vercel project `curl_craft_assured`, read through the Vercel connection | 1 Dec 2026 |
| `GIT` | Commit counts and co-author trailers counted from each repository's history | 1 Dec 2026 |

`[CONFIRM: …]` marks anything I could not verify. The concepts show these markers on the page so
you can see exactly where an answer is needed.

---

## 1. Identity and positioning

| Claim used | Source |
|---|---|
| Name: Nataraaj Shanmugam | `SITE` index.html |
| Current title: Lead SDET | `SITE` data/experience.json (Lead SDET, Jul 2024 – Present) |
| Target role: AI SDET Architect. Shown only as "open to" / "aiming for", never as a held title | `USER` |
| 11+ years in test engineering | Computed from `SITE` experience.json: May 2015 to Dec 2026 is 11 years 7 months. The current site says "10+ years" |
| Based in Bengaluru, India | `SITE` index.html footer |
| Email nataraajshanmugam08@gmail.com, LinkedIn `nataraajshanmugam-sdet`, GitHub `Nataraaj-Shanmugam` | `SITE` index.html contact section |
| Profile photo | `SITE` public/profile.jpg, resized copy in `assets/profile.jpg` |

### Copy used in every concept (wording may be laid out differently, meaning may not change)

- **Headline:** "I build AI-enabled test engineering systems."
- **Supporting line:** "Lead SDET with 11+ years in test automation. I work hands-on with Claude
  (plugins, skills, agents and MCP), and I build testing tools you can install and try today."
- **Target:** "Open to AI SDET Architect roles."
- **How I work:** "I take a system from its starting point, shape it, stabilize it, hand it over
  with clear documentation, then move to the next challenge." Shown only next to the evidence in
  section 6.

The four things a visitor should get in 10 seconds, and the proof each concept puts above the fold:

| Message | Proof shown in the first screen |
|---|---|
| SDET who builds AI-enabled test engineering systems | Headline, plus "4 plugins · 12+ skills · 30+ agents" |
| Hands-on Claude expertise: plugins, skills, agents, MCP | The same numbers, named as plugins, skills and agents, plus Appium MCP |
| Builds tools people can try | Three named tools with "Add to Chrome" / "Open the app" links |
| Architect by nature | "Start → Shape → Stabilize → Hand over" with links to the evidence |

---

## 2. Claude system for test engineering (professional work, kept general)

Facts, all from `USER`:

- 4 Claude plugins, 12+ skills and 30+ agents.
- Used for test case generation, test automation development and test healing, across web, mobile
  and API.
- Uses agent-browser and Appium MCP.
- PR review at custom-framework level, "and more".
- All built within the Claude ecosystem.

Rules the concepts follow:

- No employer, client, internal system or repository name anywhere in or near this section. No
  internal code, prompts or data.
- No claim that you built an MCP server.
- No claim that you built every item alone. Your role is shown as
  `[CONFIRM: your exact role, for example "designed the system and built N of the 4 plugins"]`.
- No results are claimed. The results slot shows `[CONFIRM: measurable results]`.

Copy used:

- Title: "A Claude system for test engineering"
- Line: "Four Claude plugins, 12+ skills and 30+ agents that generate test cases, develop test
  automation, heal broken tests and review pull requests against a custom framework, across web,
  mobile and API. Built entirely within the Claude ecosystem. Used in my day-to-day professional
  work; described here at a general level for confidentiality."

### Diagram specification

Every concept draws this same graph. Solid lines are facts. Dashed lines are marked `[CONFIRM]`.

Nodes:

| Group | Node | Status |
|---|---|---|
| Inputs | Requirements and test scenarios | `[CONFIRM: what feeds test case generation?]` |
| Inputs | Failing or broken test runs | `[CONFIRM: what triggers healing: CI failures, a manual run, both?]` |
| Inputs | Pull requests | Fact (PR review exists) |
| Core | Claude ecosystem: 4 plugins, 12+ skills, 30+ agents | Fact |
| Agent jobs | Test case generation | Fact |
| Agent jobs | Test automation development | Fact |
| Agent jobs | Test healing | Fact |
| Agent jobs | PR review at custom-framework level | Fact |
| Agent jobs | "and more" | Fact (unnamed) |
| Tools | agent-browser (web) | Fact. `[CONFIRM: used as a CLI or through MCP?]` |
| Tools | Appium MCP (mobile) | Fact |
| Tools | API testing tools | `[CONFIRM: what do the agents use for API tests?]` |
| Platforms | Web, Mobile, API | Fact |
| Outputs | Test cases | Fact (output of generation) |
| Outputs | Automated tests for web, mobile and API | Fact |
| Outputs | Healed tests | Fact |
| Outputs | Review comments on pull requests | Fact |

Edges:

| From | To | Status |
|---|---|---|
| Core | each agent job | Fact |
| Agent jobs | Tools layer (agent-browser, Appium MCP) | Fact that the system uses them. Which job uses which tool: `[CONFIRM]` |
| Pull requests | PR review | Fact |
| Each agent job | its output | Fact |
| Requirements and test scenarios | Test case generation | `[CONFIRM]` |
| Test cases | Test automation development | `[CONFIRM: do generated cases feed automation directly?]` |
| Automated tests → test run → failure | Test healing | `[CONFIRM]` (this is the healing loop) |
| Healed tests | PR review | `[CONFIRM]` (closes the review loop) |
| PR review | Merged into the framework | `[CONFIRM]` |
| A person approves before merge | anywhere in the loop | `[CONFIRM: where do people approve?]` |

---

## 3. Featured projects

All three are shown with equal room, in this order. Each has: problem, what I did, approach, what it
enabled, a journey, screenshots and try-it links. Install counts and ratings are never shown.

The project area is built from one repeated block per project, so a fourth project is added by
copying one block. No layout change is needed.

### 3.1 TestSnapper (Chrome extension)

| Field | Content | Source |
|---|---|---|
| One line | "Record a UI test once. Get step-by-step documentation with screenshots." | `TS` README |
| What it is | Chrome extension (Manifest V3) for testers. Press Start, use the site, press Stop. Every click, entry and page change becomes a numbered step with a readable field name. Review, mark Pass/Fail, export to Word, PDF, CSV, JSON or Markdown. | `TS` README, store listing |
| Problem | Manual test cases, UAT evidence and bug reports all need exact steps and screenshots. Writing them by hand is slow, and screenshots can capture sensitive data. | Derived from `TS` store listing "Good for" and privacy sections |
| What I did | Built it end to end: recorder, review page, exports, tests, store listing and docs. Only committer: 140 commits since 30 Jul 2025, 101 of them with Claude Code as co-author. Published on the Chrome Web Store. | `GIT`, `TS` README |
| Approach | Privacy first: no servers, account, analytics or network requests. Passwords, card numbers, security codes, ID numbers, dates of birth, phone numbers and email addresses are masked before saving. Screenshots are skipped while a sensitive field has focus. | `TS` README, DEVELOPER_GUIDE |
| Approach | Readable steps: field names come from labels, ARIA and nearby text; if none is found, it asks. | `TS` README |
| Approach | Resilient recording: the service worker is the only owner of recording state and saves it on every change, so a recording survives a worker restart; recovery after a browser restart since 1.1.0. | `TS` DEVELOPER_GUIDE, CHANGELOG |
| Approach | Tested like a product: Vitest unit tests and a Playwright end-to-end suite that loads the built extension run in CI on every push and pull request. Vendored libraries are checked against pinned SHA-384 hashes. | `TS` .github/workflows/ci.yml |
| What it enabled | One run-through produces a document with numbered steps, screenshots, Pass/Fail results and report details (test case ID, build, environment, ticket). "Copy steps" pastes into a ticket. | `TS` README, store listing |
| Journey | Jul 2025 first commit · 30 Nov 2025 v1.0 first release · 15 Dec 2025 v1.1 recovery after browser restart · Feb 2026 v1.1.3 compressed storage, themes, undo/redo · 26 Sep 2026 v1.1.8 Pass/Fail, report details, screenshot masking, CI · 28 Nov 2026 v1.1.9 project site with walkthrough and sample exports | `TS` CHANGELOG, `GIT` |
| Hand-over docs | DEVELOPER_GUIDE.md, onboard.md ("your first day"), TEST_PLAN.md, RELEASE_GUIDE.md, PRIVACY_POLICY.md | `TS` repository |
| Stack | JavaScript, Chrome Manifest V3, Webpack, Vitest, Playwright, docx, jsPDF. MIT licence. | `TS` package.json, LICENSE |
| Links | Chrome Web Store: https://chromewebstore.google.com/detail/testsnapper/bmfadpkojaocmadfomifleaghfnipala · GitHub: https://github.com/Nataraaj-Shanmugam/TestSnapper | `USER`, `TS` README |
| Screenshots | `assets/shots/testsnapper-*.png`, copied from `TS` docs/img (the project's own walkthrough images, fictional demo data) | `TS` |

### 3.2 cURLCraft Assured (web app)

| Field | Content | Source |
|---|---|---|
| One line | "Paste a cURL command, edit the request visually, and get REST Assured + TestNG test code, POJOs and Maven dependencies." | `CC` README |
| Problem | API testers already have the request ("Copy as cURL" in Chrome DevTools or Postman). Turning it into a REST Assured test class, request POJOs and a pom.xml is repetitive hand work. | Derived from `CC` README overview |
| What I did | Built the React + TypeScript web app and shipped it to production on Vercel. `[CONFIRM: did you also build the Python (FastAPI) backend that does the parsing and code generation? Its repository is private.]` | `CC`, `CC3` README, `VERCEL` |
| Approach | Parses what a cURL command can carry: method, URL, headers, query and path parameters, JSON, XML and form bodies, auth, cookies, SSL and network flags. | `CC` README |
| Approach | Edit before generating: accordion sections, inline editing, a body tree for nested JSON, undo and redo. | `CC` README |
| Approach | Generates what a test project needs: a full TestNG class or a single test method, Lombok POJOs (`@Data`, `@Builder`), and a full pom.xml or only the dependencies, for Java 8, 11, 17 or 21, with JSON or XML detected automatically. | `CC` README |
| Approach | Honest about a sleeping backend: the app checks backend health, shows when it is warming up, and retries. | `CC` README |
| What it enabled | From "Copy as cURL" to a REST Assured test class in a few clicks. | `CC` README |
| V3, pre-release (not live) | Postman Collection v2.1 and OpenAPI 3 import, a batch editor, secrets masked everywhere, and a test strategy to match: unit tests with a 90% coverage gate, Playwright end-to-end and axe accessibility suites, performance budgets, and a live full-stack suite against the real backend with a live test for every P0 and P1 row of a 136-row feature matrix. 89 of 119 commits on this branch have Claude Code as co-author. | `CC3` README, docs/testing/feature-matrix.md, `GIT` |
| Journey | Sep 2025 first commit · Oct 2025 V1 code generation · Nov–Dec 2025 V2 visual editor, POJO and POM generation, XML support · 31 Dec 2025 V2 live in production on Vercel · Oct–Nov 2026 V3 in pre-release: importers, batch editor, secrets handling, test and performance suites | `GIT`, `VERCEL` |
| Stack | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix), Axios, Vercel. Backend: Python, FastAPI. | `CC` package.json, `CC3` README |
| Links | App (production): https://curlcraftassured.vercel.app · GitHub: https://github.com/Nataraaj-Shanmugam/cURL-to-Code-Convertor-FrontEnd | `VERCEL`, `USER` |
| Note shown to visitors | "The backend sleeps when idle, so the first request can take a few minutes." | `CC` README "Known issues" |
| Screenshots | `assets/shots/curlcraft-{playground,editor,codegen}.png`, rendered locally from a production-mode build of `master` (the code that is live). Backend responses come from the project's own test fixtures (`mockApi()` in `CC3` e2e/fixtures.ts) because the backend is private and unreachable from here. No phone-width shot: the `master` build overflows sideways at 390 px | `CC`, `CC3` |
| Name spelling | The concepts use "cURLCraft Assured" (your brief and the V3 social image). The live UI says "CurlCraft Assured" and its browser tab title is "Modernized Frontend" | `USER`, `CC`, `CC3` |

**Production URL used: https://curlcraftassured.vercel.app** (not the preview link). Details from
Vercel: project `curl_craft_assured`, framework Vite, region `iad1`. The live production
deployment is `dpl_AUqwU55smCJuKYynjLx5zPuzBQfC`, state READY, built on 31 Dec 2025 from branch
`preprod`, commit `3ff2d52` ("With refactoring and files cleanup"). It answered HTTP 200 on 1 Dec
2026. The newer production deployment from `master` (`e5ea08b`, same day) was cancelled, so
production runs the V2 code. The preview link you gave
(`curlcraftassured-git-release-30-…vercel.app`) is the `release/3.0` branch, and preview URLs in
this project are behind Vercel Authentication, so recruiters could not open it.

### 3.3 SpliceTap (Chrome extension)

| Field | Content | Source |
|---|---|---|
| One line | "Mock, block, delay, redirect and rewrite any API call, right in your browser. No proxy. No backend changes." | `ST` README |
| Problem | Front-end and test work stalls when an endpoint isn't built yet, an error path won't reproduce, or the network is too fast to catch a loading state. | `ST` README |
| What I did | Designed and built the extension as its only committer: 57 commits since 21 Aug 2025, 55 of them with Claude Code as co-author. Ran a structured pre-release review and fixed what it found before publishing. | `GIT`, `ST` FINDINGS.md |
| Approach | Two interception layers: in-page fetch/XHR interception for mock, block, delay and redirect; Chrome's declarativeNetRequest for header and query-parameter rules on the wire. | `ST` README Architecture |
| Approach | One copy of the logic: the matcher, placeholder engine and JSON Merge Patch are shared modules loaded in the page, the service worker and the unit tests, so they cannot drift. | `ST` README |
| Approach | Safe by default: rules and logs stay on your device. Capture keeps at most 25 responses of up to 100 KB in session storage, with a REC badge. Chaos mode shows a CHAOS badge. The CORS template is scoped to localhost. | `ST` README |
| Approach (stabilize) | A seven-perspective review (security, Web Store compliance, QA, performance, accessibility and UX, code quality, product) found 57 issues: 53 fixed, 4 declined with the reasons recorded. A headless suite that loads the real extension in Chrome then found 14 more, and a feature-by-feature comparison with Requestly found 12 more. All are fixed. Every parity claim is backed by a headless test. | `ST` FINDINGS.md, PARITY.md |
| What it enabled | Test empty, error and slow states, or build against an API that doesn't exist yet, without touching the backend or running a proxy. | `ST` README |
| Features | Six rule types (Mock, Block, Delay, Redirect, Modify Headers, Query Params); static or patch mocking (RFC 7386 JSON Merge Patch); GraphQL `operationName` matching; wildcard, regex and substring URL matching with header conditions; 14 dynamic placeholders; DevTools panel log; capture a real response into a mock or patch rule; chaos mode; 7 rule templates; import and export | `ST` README, PARITY.md |
| Journey | Aug 2025 first commit · 28 Aug 2026 pre-release review: 57 findings · 10 Oct 2026 headless suite and Requestly comparison: 26 more bugs found and fixed · Chrome Web Store `[CONFIRM: listing date]` | `GIT`, `ST` FINDINGS.md, PARITY.md |
| Hand-over docs | README architecture section, CONTRIBUTING.md, PERMISSIONS.md, PRIVACY.md, PARITY.md, FINDINGS.md. `build.sh` packages only the files the manifest references. | `ST` repository |
| Stack | JavaScript, Chrome Manifest V3, declarativeNetRequest, Jest, Puppeteer (headless Chrome), axe-core. MIT licence. | `ST` package.json, LICENSE |
| Links | Chrome Web Store: https://chromewebstore.google.com/detail/splicetap/fmchagcoihkdmocbfjfijlenagahogdg · GitHub: https://github.com/Nataraaj-Shanmugam/SpliceTap | `USER`, `ST` README |
| Screenshots | `assets/shots/splicetap-{popup,editor,devtools,overlay}.png`, rendered locally from `master` with the real unpacked extension in Chromium. The six rules are demo rules seeded for the screenshots; the hit counts and the DevTools log come from real interceptions on a local demo page that calls `api.example.com` | `ST` |

---

## 4. Career

Shown briefly, with no AI or Claude wording next to any employer.

| Years | Role | Company | One line used | Source |
|---|---|---|---|---|
| 2024 – now | Lead SDET | Kotak Mahindra Bank, Bengaluru | Building the QA function from scratch: strategy, hiring and tooling. Leads an 8-member team. | `SITE` experience.json |
| 2021 – 2024 | Lead SDET | Share.Market by PhonePe, Bengaluru | Led 3 QA pods (7 engineers) on a 5M+ user stock-trading platform. Architected a self-healing TDD framework with automatic recovery for flaky tests. Coverage from 40% to 95%; regression time down 61%. | `SITE` experience.json |
| 2019 – 2021 | Member of Technical Staff II | Verizon Data Services India, Chennai | Led a 4-engineer team that automated 1,124 end-to-end scenarios with Selenium and REST Assured. Architected a Salesforce BDD framework (Cucumber + TestNG). | `SITE` experience.json |
| 2015 – 2019 | Software Associate, Programmer Analyst | Cognizant Technology Solutions, Chennai | Automated 2,184 end-to-end tests and maintained 4,700+ Selenium suites. Mentored 10+ engineers. | `SITE` experience.json |

---

## 5. Skills (shown in context, never as a chip wall or with scores)

| Area | Skills | Where it shows | Source |
|---|---|---|---|
| AI and agents | Claude plugins, skills and agents; MCP (Appium MCP); agent-browser | Claude system (section 2) | `USER` |
| AI-assisted engineering | Claude Code as a coding partner | Co-author trailers: TestSnapper 101/140 commits, SpliceTap 55/57, cURLCraft V3 89/119 | `GIT` |
| Test automation | Java, Selenium WebDriver, TestNG, Cucumber BDD, REST Assured, Appium | Career; cURLCraft output | `SITE` skills.json, experience.json |
| Test tooling for my own products | Playwright, Puppeteer, Vitest, Jest, axe-core | TestSnapper, SpliceTap, cURLCraft V3 | `TS`, `ST`, `CC3` |
| Building tools | Chrome Extensions (Manifest V3), React + TypeScript, Vite | All three projects | `TS`, `ST`, `CC` |
| Delivery | Jenkins, GitHub Actions, Docker, AWS, Vercel | Career; TestSnapper CI; cURLCraft hosting | `SITE` skills.json, `TS`, `VERCEL` |

---

## 6. "How I work" evidence (start, shape, stabilize, hand over, next)

| Stage | Evidence used | Source |
|---|---|---|
| Start | Building a QA function from scratch: strategy, hiring and tooling. Each tool on this page went from a first commit to the Chrome Web Store or production. | `SITE` experience.json, `GIT` |
| Shape | Architected a self-healing TDD framework (PhonePe) and a Salesforce BDD framework (Verizon). SpliceTap's two-layer interception design. | `SITE` experience.json, `ST` README |
| Stabilize | Coverage 40% → 95% and regression time down 61% on a 5M+ user platform. SpliceTap: 57 review findings and 26 more bugs found and fixed before release. | `SITE` experience.json, `ST` FINDINGS.md, PARITY.md |
| Hand over | TestSnapper ships a developer guide, a first-day onboarding guide, a test plan and a release guide. Mentored 10+ engineers. | `TS` repository, `SITE` experience.json |
| Next | Now: AI-enabled test engineering with Claude. | `USER` |

### Recommendations (verbatim excerpts)

| Quote | Person | Source |
|---|---|---|
| "He doesn't just provide answers — he teaches how to think." | Praveen Krishnamoorthy, Engineering Manager, HighLevel | `SITE` data/Testimonials.json |
| "His contributions are not limited to quality assurance; he plays a key role in project and people management, driving efficiency, fostering collaboration, and ensuring smooth execution of deliverables." | Lakshminarayanan Ganesan, Lead SDET, Freshworks | `SITE` data/Testimonials.json |
| "He played a pivotal role in our BDD framework, ensuring our regression and functional testing suites were both robust and scalable." | HariVenkata Lakshmi Kumar Mynampati, Manager, Verizon | `SITE` data/Testimonials.json |

---

## 7. Contact and calls to action

- Recruiters: "Email me", LinkedIn, GitHub.
- Clients: "Need a testing tool built, or help setting up AI-assisted test engineering?"
  `[CONFIRM: are you open to freelance or consulting work, and what kind?]`
- No resume link: the current site links `Nataraaj_Shanmugam_Resume.pdf`, which is not in the
  repository.

---

## 8. Available but not used, and why

| Item | Why it is not used |
|---|---|
| Install counts, ratings | Excluded by the brief |
| "cURL to Code Converter" metrics in `data/projects.json` (50+ developers, 70% faster, 5+ languages) | The old repo name now points to the cURLCraft frontend, and its code generates Java (REST Assured + TestNG) only. The adoption numbers could not be verified |
| Links to `API_Framework_With_CodeGenerator` and `TDD_Framework` | Not publicly reachable (GitHub asks for credentials), so the links on the current site are broken for visitors |
| Hero numbers on the current site (40M+ users, 60+ engineers mentored, 8 internal tools, $7K saved) | Kept out to stay focused; several sit next to the current employer and AI tools, which conflicts with the confidentiality rule |
| Certifications (AWS Cloud Practitioner 2023, ISTQB Foundation 2018, Docker Certified Associate 2022) | Validity unclear: AWS and Docker certifications expire |
| LinkedIn posts (`data/insights.json`) | Interview-prep content; not part of this positioning. Can return later as a "Writing" link |
| SpliceTap website (nataraaj-shanmugam.github.io/SpliceTap/) | Linked from the README, but I could not open it from this session |

---

## 9. Unclear: please confirm

1. **Your role in the Claude system.** Which parts did you design or build yourself (for example,
   "designed the architecture and built 3 of the 4 plugins")? Who else worked on it?
2. **MCP servers.** Did you build any MCP servers, or only use existing ones (Appium MCP,
   agent-browser)? Nothing is claimed until you answer.
3. **Results.** Any measurable results you can share at a general level: time to automate a test
   case, share of broken tests healed, review turnaround, number of people using it.
4. **Diagram gaps.** What feeds test case generation? What triggers healing? Do generated test
   cases flow straight into automation? Do healed tests go through PR review? Where does a person
   approve?
5. **agent-browser.** Do your agents use it as a CLI or through MCP? What do they use for API tests?
6. **SpliceTap on the store.** The README still says "Chrome Web Store (coming soon)". I could not
   open the store from this session (network policy). Is the listing live, and since when?
7. **cURLCraft backend.** Did you build the FastAPI backend? Is it hosted on Render (a commit
   message mentions a sleeping Render service)? Can the page say so?
8. **cURLCraft V3.** OK to describe V3 as "in pre-release" before it ships? Its preview link needs a
   Vercel login, so the page links only to production.
9. **Old cURL converter numbers.** Are "50+ developers" and "70% faster" from the old project real
   and defensible? If yes, for which tool and where?
10. **Employer names.** The career section names employers, as your current site does. The Claude
    section names none. Because the Claude work is at your current job, a reader could still link
    them. Keep the current employer's name, or hide it?
11. **Career metrics.** Are the numbers in section 4 (copied from your current site) still accurate,
    and can you defend each one in an interview?
12. **SpliceTap review.** FINDINGS.md says "seven independent read-only reviewers" examined the
    code. Were these Claude agents you set up? If so, it is a public example of your multi-agent
    review method and the page can say so.
13. **Client work.** Are you open to freelance or consulting projects? What kind?
14. **Domain.** cURLCraft V3's footer links to nataraaj.dev. Is that where the new portfolio will
    live?
15. **Resume.** Do you want a resume PDF linked? None is in the repository.
16. **Recommendations.** OK to keep quoting the three LinkedIn recommendations?
17. **Photo.** OK to use `public/profile.jpg`?

### Things I could not check from this session

- The Chrome Web Store pages for TestSnapper and SpliceTap, the four reference sites, GitHub Pages
  sites and the live cURLCraft app in a browser. The session's network policy blocks them
  (proxy 403). Store details come from the repositories (`TS` STORE_LISTING.md, `ST` README); the
  cURLCraft production URL and status come from the Vercel connection.

---

## 10. Round 2 (`portfolio.html`): new copy lines and their sources

Round 2 uses the same facts as round 1, written shorter. Lines that are new or reworded:

| Line on the page | Source |
|---|---|
| Hero: "Hands-on with Claude plugins, skills, agents and MCP. I take test systems from first idea to a clean handover." | `USER` (Claude skills); section 6 evidence (start to hand over) |
| Approach: "From a blank page to a clean handover." / "I start the system, shape it, stabilize it and hand it over with clear documentation. Then I move to the next challenge." | `USER` (how you work), backed by section 6 |
| Approach step "Hand over": "TestSnapper ships with developer, onboarding, test plan and release guides." | `TS` repository |
| Claude system note: "Plugins, skills and agents I work with every day in my professional role, described here at a general level. No internal code, prompts or data are shown." | `USER` |
| Claude system job tiles: "Writes test cases", "Develops automated tests", "Repairs broken tests", "At custom-framework level" | `USER` |
| Claude system, API row: "Part of the same system" | `USER` (system works across web, mobile and API) |
| Experience summary: "Large end-to-end suites, BDD and TDD frameworks, and QA functions built from scratch." | `SITE` experience.json |
| SpliceTap "What I did": "Built it as the only committer, then ran a seven-angle review and worked through every finding before release." | `GIT`, `ST` FINDINGS.md (53 fixed, 4 declined with reasons) |
| Recommendation (Praveen Krishnamoorthy): "Nataraaj has a unique ability to break down complex concepts into clear, actionable thinking." | `SITE` data/Testimonials.json (verbatim). Used instead of the round 1 excerpt, which contains an em-dash |
| Recommendation (Lakshminarayanan Ganesan), shortened: "His contributions are not limited to quality assurance; he plays a key role in project and people management." | `SITE` data/Testimonials.json (verbatim, first half) |

Design rules followed in round 2 come from the repository's own skills
(`.claude/skills/design-taste-frontend`, `.claude/skills/high-end-visual-design`): Geist type, one accent
colour (the NS logo blue, #0866C1), Phosphor Light icons, no em-dashes, at most three small labels
above headings, no scroll listeners, and review notes hidden until switched on. Light theme only, as
you asked; the skills' dark-mode rule was not applied.

### Styles 2 and 3 (`portfolio-bold.html`, `portfolio-editorial.html`)

Same copy as style 1 (`portfolio.html`), laid out differently. Extra lines:

| Line on the page | Source |
|---|---|
| Style 2 info strip: "Lead SDET", "11+ years in test automation", "Open to AI SDET Architect roles" | Section 1 |
| Style 2 cube faces: "Generate test cases", "Automate web, mobile and API tests", "Heal broken tests", "Review pull requests" | `USER` (the four jobs of the Claude system) |
| Style 3 standfirst: "Two Chrome extensions and a web app, each taken from a first commit to the Chrome Web Store or production." | `GIT`, `VERCEL`, `TS`, `ST` |
| Style 3 print captions ("The review page after a recording.", "The toolbar popup.", "Generated test code, POJOs and pom.xml.", "Paste a cURL command.", "The rule editor over a demo page.", "Six demo rules.") | What each screenshot shows (section 3) |
