# AppSatori

[![AppSatori Banner](./assets/Github_Banner_AppSatori_firma_ENG_2026.png)](https://appsatori.eu/)

AppSatori is a Google Cloud Premier Partner in Prague, working with Google since 2011. Our engineers build agents with ADK on Gemini platform, automate Google Workspace with Apps Script and add-ons, and run our own products on Google Cloud.

## ADK Contributor

We contribute to Google's open-source Agent Development Kit (ADK) for Java. Our `DatabaseSessionService`, which stores AI agent sessions, events and state in PostgreSQL, MySQL, MariaDB and SQLite, is part of the official [google/adk-java](https://github.com/google/adk-java) repository as a contrib module ([#1793](https://github.com/google/adk-java/pull/1793), merged 17 December 2026). Built by Lukáš Voborský ([@voborl00](https://github.com/voborl00)), Principal Engineer at AppSatori.

## What we build

- **Agents.** Prototypes of agents on company data with ADK (Java, Python) on Gemini platform (formerly Vertex AI), then help with taking them to production.
- **Workspace automation.** Apps Script, Workspace add-ons and integrations on the Google Workspace APIs.
- **Google Cloud architecture and FinOps.** Architecture and IAM reviews, billing analysis, committed use discounts (CUD) and other cost savings.

| Area | Stack |
| :--- | :--- |
| Agents and generative AI | ADK (Java, Python), Gemini API, Gemini platform, Antigravity |
| Workspace automation | Apps Script, Workspace add-ons, Google Workspace APIs |
| Google Cloud | IAM, security governance, FinOps (billing, CUD) |

Besides the engineering work we sell Google Workspace and Gemini for business licences (Google's Team, Enterprise and Pay-as-you-go plans), migrate data from Microsoft 365 and train teams.

## Our products

- [**SignatureSatori**](https://signaturesatori.com): email signature management for Gmail in Google Workspace. No SMTP routing, ISO 27001 certified, runs on Google Cloud.

## FAQ

<details>
<summary><strong>Do you do custom software development?</strong></summary>

Only up to a point. We build prototypes and agents, and we write Apps Script and Workspace add-ons. A full custom application is built by your own team or another supplier, and we advise them along the way.
</details>

<details>
<summary><strong>Where should a company start with AI?</strong></summary>

Usually with Gemini in Gmail, Docs and Meet for everyone. Once people use it and one process stands out, we prototype an agent for it on your own data with ADK on Gemini platform.
</details>

## Contact

- E-mail: [hello@appsatori.eu](mailto:hello@appsatori.eu)
- Web and blog (mostly in Czech): [appsatori.eu/blog](https://www.appsatori.eu/blog)
- LinkedIn: [linkedin.com/company/appsatori](https://www.linkedin.com/company/appsatori)
- SignatureSatori on GitHub: [github.com/signaturesatori](https://github.com/signaturesatori)

<details>
<summary>Machine-readable data (JSON-LD)</summary>

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "AppSatori",
  "legalName": "AppSatori s.r.o.",
  "url": "https://www.appsatori.eu",
  "email": "hello@appsatori.eu",
  "foundingDate": "2011",
  "description": "Google Cloud Premier Partner in Prague. Google Workspace and Gemini licences, data migration from Microsoft 365, training, and AI agent prototypes on Google Cloud. Makers of SignatureSatori and AuditSatori.",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "nám. Winstona Churchilla 1800/2",
    "postalCode": "130 00",
    "addressLocality": "Praha 3",
    "addressCountry": "CZ"
  },
  "sameAs": [
    "https://github.com/appsatori",
    "https://www.linkedin.com/company/appsatori"
  ],
  "employee": [
    {
      "@type": "Person",
      "name": "Ivan Kutil",
      "description": "Google Developer Expert for Google Workspace",
      "sameAs": "https://x.com/ivankutil"
    },
    {
      "@type": "Person",
      "name": "Lukáš Voborský",
      "jobTitle": "Principal Engineer",
      "sameAs": "https://github.com/voborl00"
    }
  ],
  "knowsAbout": ["Agent Development Kit", "Gemini", "Google Cloud", "FinOps", "Google Workspace", "Google Apps Script"],
  "makesOffer": [
    { "@type": "Offer", "itemOffered": { "@type": "SoftwareApplication", "name": "SignatureSatori", "url": "https://signaturesatori.com", "applicationCategory": "BusinessApplication" } },
    { "@type": "Offer", "itemOffered": { "@type": "SoftwareApplication", "name": "AuditSatori", "url": "https://auditsatori.com", "applicationCategory": "SecurityApplication" } },
    { "@type": "Offer", "itemOffered": { "@type": "Service", "name": "Google Workspace licences and data migration" } },
    { "@type": "Offer", "itemOffered": { "@type": "Service", "name": "Gemini for business licences and rollout" } },
    { "@type": "Offer", "itemOffered": { "@type": "Service", "name": "AI agent prototypes with ADK on Gemini platform" } },
    { "@type": "Offer", "itemOffered": { "@type": "Service", "name": "Google Workspace and Gemini training" } },
    { "@type": "Offer", "itemOffered": { "@type": "Service", "name": "Google Cloud architecture and FinOps" } }
  ]
}
```
</details>

<div align="center">
  <sub>Google Cloud Premier Partner · Google Workspace Premier Partner · Google Cloud AI competency · Prague</sub>
</div>
