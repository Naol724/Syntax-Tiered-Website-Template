# Tiered Website Template Suite — Small, Medium & Premium Packages

**Syntax Software Solutions — Internship Project Documentation**

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Project Timeline](#project-timeline)
3. [Features by Tier](#features-by-tier)
4. [Setup & Installation](#setup--installation)
5. [AI Chat Assistant](#ai-chat-assistant)
6. [Testing & Quality Assurance](#testing--quality-assurance)

---

## Project Overview

**Project Name:** Tiered Website Template Suite — Small, Medium & Premium Packages

**Purpose:**
This project was developed as part of a software development internship at Syntax Software Solutions, an Ethiopian software agency based in Addis Ababa. The goal was to create three website templates representing the agency's standard service tiers — **Small**, **Medium**, and **Premium** — which can be presented to prospective clients as concrete examples of what each package includes. These templates allow the agency's sales and client teams to clearly communicate the scope, features, and value of each pricing tier during client onboarding.

**Business Concept:**
To ensure realistic and cohesive design across all three tiers, the templates were built around a single fictional business concept: **[your niche, e.g., "a private security services company"]**. This allows direct comparison between tiers, as each successive package builds upon the same brand identity while adding more pages, features, and functionality.

**Technology Stack:**
- **Frontend:** React, Next.js (App Router), TypeScript
- **Styling:** Tailwind CSS
- **Database:** **[MongoDB or PostgreSQL — specify which]**, used for contact form submissions, content storage, and (in the Premium tier) user authentication and dashboard data
- **AI Integration:** A multilingual AI chat assistant (Premium tier) built using a Next.js API route, enabling visitors to ask questions about the business and receive responses in their preferred language

**Project Timeline:**
The project was completed over a 6-week internship period. See [Project Timeline](#project-timeline) for the detailed week-by-week breakdown.

---

## Project Timeline

The project followed a structured 6-week schedule, progressing from foundational development through to final quality assurance.

| Week | Focus | Description |
|---|---|---|
| **Week 1** | Small Tier Development | Designed and built the Small package — core pages (Home, About, Services, Contact), responsive layout, and shared design system/component library used across all tiers. |
| **Week 2** | Medium Tier Development | Extended the Medium package — added Portfolio/Gallery, Blog/News, and Testimonials pages, animations, and enhanced SEO. |
| **Weeks 3-4** | Premium Tier Development | Built the Premium package — user authentication, admin dashboard, booking/inquiry system, and the multilingual AI chat assistant. |
| **Week 5** | Manual & Automated Testing | Conducted manual testing across browsers and devices, and wrote automated test cases (e.g., using Cypress) covering forms, authentication, navigation, and the AI chat assistant. Bugs identified during this phase were logged and fixed. |
| **Week 6** | Performance Testing | Ran performance audits (Lighthouse) across all three tiers, optimized load times (image compression, lazy loading, code splitting), and finalized documentation. |

---

## Features by Tier

### Small Package — "Starter" Tier

**Pages (3-4):**
- Home
- About
- Services
- Contact

**Key Features:**
- Fully responsive design (mobile, tablet, desktop)
- Hero section with business introduction
- Service highlights overview
- Contact form (submissions stored via [MongoDB/Postgres])
- Basic SEO setup (meta tags, page titles)

**Target Client:**
Solo entrepreneurs, small local businesses, or new startups that need a professional online presence but don't yet require advanced functionality.

---

### Medium Package — "Growth" Tier

**Pages (5-7):**
- Everything in Small, plus:
- Portfolio/Gallery page
- Blog or News section
- Testimonials page

**Key Features (adds on top of Small):**
- Animated UI elements and transitions
- Image gallery with filtering/categories
- Blog/news section for ongoing content updates
- Client testimonials display
- Improved SEO (sitemap, structured metadata)
- Enhanced contact form with validation

**Target Client:**
Established small-to-medium businesses that want to showcase their work, build credibility through testimonials/content, and present a more polished brand image.

---

### Premium Package — "Pro" Tier

**Pages (7+):**
- Everything in Medium, plus:
- Dashboard/Admin panel (login-protected)
- Booking/Appointment or inquiry management page

**Key Features (adds on top of Medium):**
- User authentication (login/signup)
- Admin dashboard for managing bookings/leads/content
- AI-powered chat assistant — answers visitor questions, supports multiple languages (English, Amharic, Oromo, etc.)
- Database-backed booking or request system
- Advanced interactivity (e.g., filterable content, dynamic data loading)

**Target Client:**
Growing businesses that need more than a website — they need a small functional system (booking management, lead tracking, automated customer support) integrated into their online presence.

---

### Feature Comparison

| Feature | Small | Medium | Premium |
|---|---|---|---|
| Pages | 3-4 | 5-7 | 7+ |
| Responsive design | ✅ | ✅ | ✅ |
| Contact form | ✅ | ✅ (enhanced) | ✅ |
| Blog/News | ❌ | ✅ | ✅ |
| Gallery/Portfolio | ❌ | ✅ | ✅ |
| Testimonials | ❌ | ✅ | ✅ |
| User authentication | ❌ | ❌ | ✅ |
| Admin dashboard | ❌ | ❌ | ✅ |
| AI chat assistant | ❌ | ❌ | ✅ |
| Booking/request system | ❌ | ❌ | ✅ |

---

## Setup & Installation

> *To be completed once the final tech stack and environment configuration are confirmed.*

**Prerequisites:**
- Node.js [version]
- [npm / yarn / pnpm]
- [MongoDB / PostgreSQL] instance (local or hosted)

**Environment Variables:**
```
DATABASE_URL=
AI_API_KEY=
NEXTAUTH_SECRET=
```

**Installation Steps:**
```bash
# Clone the repository
git clone [repo-url]

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local

# Run database migrations / setup (if applicable)
[command here]

# Start the development server
npm run dev
```

---

## AI Chat Assistant

### Overview
The Premium tier includes an AI-powered chat assistant embedded as a floating widget on the website. Visitors can ask questions about the business — services offered, operating hours, location, pricing tiers, or general inquiries — and receive accurate, conversational responses in real time. The assistant automatically detects and responds in whichever language the visitor uses (e.g., English, Amharic, Oromo), making it accessible to a broader range of users without requiring separate translated versions of the chat interface.

### How It Works

**Frontend:**
A chat widget component (fixed-position bubble, typically bottom-right of the screen) provides a message input field and conversation history display. When a user sends a message, it's forwarded to a backend API route rather than calling the AI provider directly — this keeps the API key secure and never exposes it to the browser.

**Backend (API Route):**
A Next.js API route (`/api/chat`) receives the user's message, attaches a **system prompt**, and forwards the request to the **[Anthropic/OpenAI]** API. The response is then returned to the frontend and displayed in the chat widget.

**System Prompt:**
The system prompt contains structured information about the business — name, services offered, operating hours, location, contact details, and pricing tier descriptions. This grounds the AI's responses in accurate, business-specific information rather than relying on general knowledge, and reduces the chance of incorrect or made-up answers.

**Multilingual Support:**
No separate translation logic is required. The system prompt includes an instruction such as "Always respond in the same language the user writes in," and the underlying AI model handles language detection and response generation automatically.

### Usage Limits & Cost Considerations
Each message exchanged with the AI assistant incurs a small per-request cost from the API provider. For demo/portfolio purposes, this is negligible, but for production deployment on a real client site, the following should be considered:
- Setting a reasonable per-session message limit to prevent excessive usage
- Monitoring API usage through the provider's dashboard
- Budgeting a small monthly allowance based on expected site traffic
- Optionally caching common Q&A pairs to reduce repeat API calls for frequently asked questions

### Customizing for a Real Client
To adapt this feature for an actual client, the following steps are needed:
1. Replace the placeholder business information in the system prompt with the client's real details (services, hours, location, FAQs, pricing).
2. Generate a new API key under the client's own account (or the agency's billing account, depending on the service arrangement) and update the environment variable.
3. Optionally adjust the assistant's tone/personality in the system prompt to match the client's brand voice (formal, friendly, technical, etc.).
4. Test the assistant with sample questions in multiple languages relevant to the client's customer base to confirm accuracy and tone.

This design allows the same chat widget code to be reused across different client projects — only the system prompt and API credentials need to change.

---

## Testing & Quality Assurance

### Overview
QA was conducted across the final two weeks of the internship: **Week 5** focused on manual and automated functional testing (cross-browser, responsive, and test-case coverage), while **Week 6** focused on performance testing and optimization.

### Cross-Browser & Responsive Testing

| Browser | Desktop | Tablet | Mobile |
|---|---|---|---|
| Chrome | [✅/❌] | [✅/❌] | [✅/❌] |
| Firefox | [✅/❌] | [✅/❌] | [✅/❌] |
| Safari | [✅/❌] | [✅/❌] | [✅/❌] |
| Edge | [✅/❌] | [✅/❌] | [✅/❌] |

**Screen sizes tested:** [e.g., 320px, 768px, 1024px, 1440px]

**Issues identified:** [e.g., layout shifts on mobile nav, image overflow on tablet]

### Functional Test Cases

**Contact/Inquiry Forms**
- [ ] Required field validation (empty submissions blocked)
- [ ] Email format validation
- [ ] Successful submission confirmation displayed
- [ ] Data correctly saved to [MongoDB/Postgres]
- [ ] Error handling when database is unreachable

**Authentication (Premium tier)**
- [ ] Signup with valid credentials
- [ ] Login with correct/incorrect credentials
- [ ] Session persistence across page reloads
- [ ] Logout functionality
- [ ] Protected routes redirect unauthenticated users

**Navigation**
- [ ] All menu links route to correct pages
- [ ] Mobile menu opens/closes correctly
- [ ] No broken links or 404 errors
- [ ] Active page highlighting in nav

**AI Chat Assistant**
- [ ] Widget opens/closes correctly
- [ ] Responds accurately to business-related questions
- [ ] Correctly detects and responds in [English/Amharic/Oromo]
- [ ] Handles empty input gracefully
- [ ] Displays error message if API call fails
- [ ] Message limit/usage cap functions as expected

### Bugs Found & Fixed

| # | Bug Description | Severity | Status |
|---|---|---|---|
| 1 | [example: Mobile nav overlaps hero text] | [Low/Med/High] | [Fixed] |
| 2 | | | |
| 3 | | | |

### Performance Results (Lighthouse)

| Metric | Small | Medium | Premium |
|---|---|---|---|
| Performance | [score] | [score] | [score] |
| Accessibility | [score] | [score] | [score] |
| Best Practices | [score] | [score] | [score] |
| SEO | [score] | [score] | [score] |

**Optimizations applied:** [e.g., image compression, lazy loading, code splitting]

---

*Document prepared by [Naol Gonfa] — Syntax Software Solutions Internship Program, 2026*
