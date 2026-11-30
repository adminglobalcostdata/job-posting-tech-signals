# Company Tech Stack & Hiring Signals from Job Posts

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/job-posting-tech-signals) ![Pricing](https://img.shields.io/badge/pricing-pay%20per%20result-green) ![AI](https://img.shields.io/badge/AI-LLM%20powered-purple)

Give a company job board (Greenhouse, Lever, Ashby) or a name: get its tech stack counted over every open job, the teams hiring, and what it is building and likely to buy, each signal quoted from a posting. Pay per company.

**Run it on Apify (no install, no API key to manage):** [Company Tech Stack & Hiring Signals from Job Posts](https://apify.com/phonic_lily/job-posting-tech-signals)

## Example input
```json
{
  "companies": [
    "https://job-boards.greenhouse.io/stripe",
    "https://jobs.lever.co/palantir",
    "https://jobs.ashbyhq.com/notion"
  ]
}
```

## Example output (real run, shortened)
```json
{
  "input": "https://job-boards.greenhouse.io/stripe",
  "company": "Stripe",
  "ats": "greenhouse",
  "board_url": "https://job-boards.greenhouse.io/stripe",
  "open_postings": 769,
  "posted_last_30_days": 249,
  "remote_share_percent": 14.6,
  "departments": [
    {
      "name": "Account Executives (EMEA)",
      "count": 53
    },
    {
      "name": "Account Executives (APAC)",
      "count": 28
    },
    {
      "name": "General University",
      "count": 25
    },
    {
      "name": "Product Design",
      "count": 14
    }
  ],
  "locations": [
    {
      "name": "Dublin",
      "count": 59
    },
    {
      "name": "Singapore",
      "count": 52
    },
    {
      "name": "London",
      "count": 34
    },
    {
      "name": "Bengaluru",
      "count": 25
    }
  ],
  "seniority": [
    {
      "name": "mid / unspecified",
      "count": 452
    },
    {
      "name": "manager / lead",
      "count": 213
    },
    {
      "name": "staff/principal",
      "count": 52
    },
    {
      "name": "director+",
      "count": 24
    }
  ],
  "technologies": [
    {
      "name": "SQL",
      "count": 152,
      "share": 19.8
    },
    {
      "name": "Python",
      "count": 89,
      "share": 11.6
    },
    {
      "name": "Ruby",
      "count": 86,
      "share": 11.2
    },
    {
      "name": "Java",
      "count": 76,
      "share": 9.9
    }
  ],
  "initiatives": [
    {
      "initiative": "Développer et renforcer une infrastructure financière programmable permettant aux entreprises de toutes tailles de démarrer, accepter les paiements et accélérer leur croissance",
      "evidence": "Stripe is a financial infrastructure platform for businesses. Millions of companies—from the world's largest enterprises to the most ambitious startups—use Stripe to accept payments, grow their revenue, and accelerate new business opportunities.",
      "teams": [
        "Product Design",
        "Engineering",
        "Account Executives"
      ]
    },
    {
      "initiative": "Créer et déployer un produit de facturation basé sur l'utilisation nommé Metronome pour aider les entreprises logiciel à offrir des modèles flexibles de tarification et simplifier la gestion financière",
      "evidence": "Metronome is a usage-based billing platform and a Stripe product. It helps modern software companies launch products faster, offer flexible pricing models, and streamline finance workflows.",
      "teams": [
        "Metronome - R&D",
        "Solutions Architecture"
      ]
    },
    {
      "initiative": "Construire une nouvelle plateforme de paiements utilisant les stablecoins pour faciliter des paiements internationaux plus rapides et moins coûteux via Bridge",
      "evidence": "We're creating an entirely new payments platform, built with stablecoins, to simplify global money movement. Bridge enables faster, cheaper payments and borderless access to dollars via stablecoins.",
      "teams": [
        "Bridge - R&D",
        "Account Executives",
        "Solutions Architecture"
      ]
    },
    {
      "initiative": "Renforcer la vente et la monétisation des startups IA par un focus dédié sur ce segment avec une équipe spécialisée en ventes IA",
      "evidence": "The AI GTM team is focused on helping AI-native businesses monetize and scale.",
      "teams": [
        "GEO Sales HQ (EMEA)",
        "GEO Sales HQ (NA)"
      ]
    }
  ],
  "signals": [
    {
      "type": "AI adoption",
      "signal": "Intégration poussée de l'IA dans les opérations marketing pour automatiser et accélérer les workflows",
      "evidence": "We're building a team of Forward Deployed AI Accelerators (FDAs) embedded directly with marketing cohorts to make AI the default mode for all work."
    },
    {
      "type": "new product",
      "signal": "Lancement de Metronome, une plateforme de facturation basée sur l'utilisation conçue pour les logiciels modernes",
      "evidence": "Metronome is a usage-based billing platform and a Stripe product."
    },
    {
      "type": "new product",
      "signal": "Création d'un système de paiement stablecoin nommé Bridge pour les paiements transfrontaliers plus rapides et économiques",
      "evidence": "We're creating an entirely new payments platform, built with stablecoins, to simplify global money movement."
    },
    {
      "type": "scaling infrastructure",
      "signal": "Élargissement du coverage commercial sur les startups IA avec des équipes dédiées en EMEA et Amériques",
      "evidence": "The AI GTM team is focused on helping AI-native businesses monetize and scale."
    }
  ],
  "likely_needs": [
    {
      "need": "Outils d'automatisation IA pour les processus marketing et opérationnels",
      "because": "Adoption massive de l'IA dans les équipes marketing et systèmes internes"
    },
    {
      "need": "Solutions de sécurité avancées pour la détection et prévention de la fraude",
      "because": "Renforcement continu de la plateforme Radar pour la lutte contre la fraude"
    },
    {
      "need": "Services et technologies pour les paiements en stablecoins",
      "because": "Développement de la plateforme Bridge pour faciliter les paiements transfrontaliers"
    },
    {
      "need": "Outils de gestion et facturation flexibles basés sur l'utilisation",
      "because": "Lancement de Metronome, plateforme de facturation usage-based"
    }
  ],
  "summary": "Stripe se concentre sur l'extension de son infrastructure financière programmable, en intégrant des technologies d'IA avancées dans le marketing, la facturation, la sécurité et les paiements, notamment via des produits comme Metronome et Bridge. L'entreprise recrute fortement dans les ventes, solut…",
  "postings_read_by_ai": 40,
  "ai_model": "openai/gpt-4.1-mini",
  "ai_tokens": 11165,
  "analyzed_at": "2026-11-26T15:50:40.004Z"
}
```
Full items: [`example-output.json`](example-output.json).

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/job-posting-tech-signals').call(run_input={"companies": ["https://job-boards.greenhouse.io/stripe", "https://jobs.lever.co/palantir", "https://jobs.ashbyhq.com/notion"]})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~job-posting-tech-signals/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d @example-input.json
```
It also works as a tool for AI agents through the Apify MCP server: `https://mcp.apify.com?tools=phonic_lily/job-posting-tech-signals`.

## Use this tool when…

- you sell software or services and want to know **which accounts are building what** before you reach out;
- you research a company (investor, analyst, recruiter, competitor watch) and want its **tech stack and priorities** from evidence, not guesses;
- you track a list of companies and want to see **which teams are growing** and where.

## What it does

Give a company job board link (**Greenhouse, Lever or Ashby**) or just a company name. The Actor reads **every open posting** through the board's public API and returns, per company:

- **technologies** (Python, Kubernetes, Snowflake, Salesforce, SOC 2…) with the number and share of postings that mention each one: plain text matching over all postings, no AI guess;
- **departments, locations, seniority mix, remote share**, and how many jobs were posted in the last 30 days;
- **initiatives**: what the company is building, launching or changing, each with a short **quote from a posting** and the teams hiring for it;
- **signals**: expansion to a new market, new product, AI adoption, migration, compliance, infrastructure scaling, go-to-market build-out, each quoted;
- **likely needs**: tools or services the company is likely to buy, and a three-sentence **summary**.

Company boilerplate repeated in every posting is removed before the AI reads them, and the sample is spread over departments so one big team does not hide the others.

## Quick start

```json
{
  "companies": [
    "https://job-boards.greenhouse.io/stripe",
    "https://jobs.lever.co/palantir",
    "https://jobs.ashbyhq.com/notion"
  ]
}
```

A plain name (`"datadog"`) is tried on Greenhouse, Lever and Ashby.

## Output (one item per company)

| field | meaning |
|---|---|
| `company`, `ats`, `board_url` | where the postings come from |
| `open_postings`, `posted_last_30_days`, `remote_share_percent` | hiring volume |
| `technologies[]` | `name`, `count` (postings), `share` (% of postings) |
| `departments[]`, `locations[]`, `seniority[]` | `name`, `count` |
| `initiatives[]` | `initiative`, `evidence` (quote), `teams[]` |
| `signals[]` | `type`, `signal`, `evidence` (quote) |
| `likely_needs[]` | `need`, `because` (the signal behind it) |
| `summary` | three sentences for a salesperson or an analyst |

## Honest scope

- Only companies that publish on **Greenhouse, Lever or Ashby** public boards (Workday, LinkedIn and Indeed are not read). A company with no board found is skipped and **not billed**.
- Technology counts are word matching: a posting that says "no Java experience needed" still counts for Java. Use the `share` column, not single mentions.
- Initiatives and signals are read from a sample of postings (80 by default, up to 150); every one carries a quote you can check.

## Pricing

Pay per company analysed. The AI call runs through Apify's OpenRouter integration and is billed to your Apify account at OpenRouter rates.

## More AI research Actors

- [EU Tender Bid/No-Bid Qualifier](https://apify.com/phonic_lily/tender-bid-qualifier): scores EU public tenders (TED) against your company profile: go, no-go or check.
- [Privacy Policy & Terms Change Explainer](https://apify.com/phonic_lily/policy-change-explainer): explains what changed in a privacy policy or terms page since an earlier version.
- [Datasheet to Specs](https://apify.com/phonic_lily/datasheet-to-specs): turns any product PDF datasheet into structured JSON specifications.
- [Podcast & YouTube Sponsor Finder](https://apify.com/phonic_lily/podcast-youtube-sponsor-finder): lists the sponsors of any podcast or YouTube channel, with codes, counts and dates.

## Data sources
- **Greenhouse**: https://boards-api.greenhouse.io/v1/boards/{company}/jobs (public job board API)
- **Lever**: https://api.lever.co/v0/postings/{company} (public postings API)
- **Ashby**: https://api.ashbyhq.com/posting-api/job-board/{company} (public job board API)

## Feedback
Found a wrong result or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/job-posting-tech-signals.html](https://adminglobalcostdata.github.io/datasets/job-posting-tech-signals.html).

Same theme:
- [EU Tender Bid Qualifier: Go/No-Go on TED Tenders](https://github.com/adminglobalcostdata/tender-bid-qualifier)
- [Privacy Policy & Terms Change Explainer (AI)](https://github.com/adminglobalcostdata/policy-change-explainer)
- [PDF Datasheet to Specs JSON: Any Manufacturer (AI)](https://github.com/adminglobalcostdata/datasheet-to-specs)
- [Podcast & YouTube Sponsor Finder - Ads, Codes](https://github.com/adminglobalcostdata/podcast-youtube-sponsor-finder)
