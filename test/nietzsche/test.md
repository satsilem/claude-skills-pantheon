# Nietzsche — Test

**Skill:** The Challenger — Adversarial Thinking / Devil's Advocate
**Trigger phrase used:** "Nietzsche, challenge this"

---

## Prompt

> "Nietzsche, challenge this — we're going to build our own CRM instead of using Salesforce. We'll save $80K/year in licenses, fully own our data, and build exactly the features our sales team needs."

---

## Without Skill (Generic Response)

Building your own CRM is ambitious. Make sure you've fully scoped the engineering effort and have realistic estimates for development and maintenance time. Salesforce is expensive, but it has a lot of built-in functionality that would take significant effort to replicate. Consider whether the savings justify the build cost and ongoing maintenance burden.

---

## With Skill

**Premise accepted for stress-testing. Here's what you haven't accounted for.**

---

**Challenge 1: You're comparing $80K/year in license costs to $0 in build costs — that's not the real comparison**

A basic CRM covers: contact management, pipeline tracking, activity logging, email integration, reporting, user permissions, API integrations (email, calendar, marketing tools), mobile access, search, data export, and uptime.

Estimate the engineering cost to build and maintain those features at your current team's fully loaded rate. If it takes 2 engineers 3 months to build a v1 (conservative), that's roughly $120–180K in labor before you've saved a cent. And v1 won't cover everything Salesforce does.

*The $80K/year saving may not appear for 2–3 years, if ever.*

---

**Challenge 2: "Build exactly what we need" assumes you know what you need**

Sales process requirements change. The CRM you build today for a 10-person team will be wrong for a 30-person team. Salesforce's flexibility is a product of years of edge cases from thousands of companies. Your custom build will encounter those edge cases one by one — and you'll have to pay engineering to solve each of them.

*What's your plan when sales leadership changes and wants different pipeline stages, a new approval workflow, or a new reporting structure?*

---

**Challenge 3: You won't own the integration burden**

Salesforce has hundreds of pre-built integrations (email, marketing automation, support, accounting, calendars). Every integration your custom CRM needs, you build. Every time an external API changes, you maintain.

*Which integrations does your sales team currently rely on, and who's maintaining those connections when they break?*

---

**Challenge 4: Data ownership is real — but it's not unique to building your own**

You can export your Salesforce data. The lock-in fear is real but often overstated. And a self-hosted CRM introduces a different risk: you own the data and the responsibility for its security, backup, and compliance. That's not free.

---

**Challenge 5: Sales teams don't actually want new tools — they want familiar ones**

Adoption is the silent killer of internal tools. If your sales team is used to Salesforce (or any established CRM), switching to an internal tool they didn't choose creates friction, change resistance, and shadow spreadsheets. Custom tools often end up underused because they lack the polish of years of product iteration.

---

**The question you should answer before proceeding:**

Which is actually more expensive — paying Salesforce, or paying engineers to build and maintain a system that will always be one sprint behind what the sales team actually needs?

*If the answer is still "build it," I'd want to see the 3-year cost model before agreeing.*
