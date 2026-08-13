# Logistics Business Platform

**A reusable digital platform for logistics providers, freight businesses, transport operators, and supply-chain service companies.**

Part of the **Enterprise Intelligence Suite** — modular, white-label products designed to adapt across organizations and sectors.

## Overview

Logistics Business Platform combines commercial presentation, service discovery, quotation flows, shipment visibility, customer engagement, and AI-assisted interaction in a configurable digital experience. Organization identity and operational integrations are intentionally separated from the reusable product core.

## Core capabilities

- Logistics service catalog
- B2B / B2C / B2G service journeys
- Digital quotation requests
- Shipment tracking experience
- Contact and lead capture
- Customer-facing AI assistant
- Bilingual / multilingual support
- Responsive commercial website
- Admin and operational views
- Data-service integration layer

## Architecture

```text
Customer Experience
├── Services
├── Quotations
├── Tracking
├── Contact
└── AI Assistant
        │
        ▼
Business Modules
├── Leads & Requests
├── Shipment Data
├── Content & Localization
└── Operational Integrations
        │
        ▼
Tenant + Brand Configuration
├── Organization Identity
├── Service Catalog
├── Contact Channels
├── Domains
└── Theme
```

## Technology

- React
- TypeScript
- Vite
- Tailwind CSS
- Supabase-compatible data services
- Serverless API endpoints
- Internationalization
- Vercel-compatible deployment

## Local development

```bash
npm install
npm run dev
```

Copy `.env.example` to your local environment file and provide your own development values.

**Never commit production API keys, customer records, shipment data, private endpoints, access tokens, or tenant credentials.**

## White-label model

The product core should remain logistics-focused but organization-neutral. Logos, business names, service descriptions, contact details, tracking integrations, domains, language defaults, and visual themes should be supplied through tenant configuration.

## Enterprise Intelligence Suite

| Product | Focus |
|---|---|
| [**Growth & Opportunity OS**](https://github.com/musu-deep/araak-marketing) | Growth, marketing, opportunities and tenders |
| [**Executive Office OS**](https://github.com/musu-deep/araak-ceo) | Executive office, decisions and follow-up |
| [**Strategy Execution OS**](https://github.com/musu-deep/araak-development-command-center) | Strategy, initiatives, KPIs and execution |
| **Logistics Business Platform** | Logistics services and digital customer journeys |
| [**Learning & Academy OS**](https://github.com/musu-deep/Araak-university) | Learning, academies and capability development |
| [**Live Broadcast Studio**](https://github.com/musu-deep/SAKINAH-LIVE-Android) | Mobile live broadcasting and interactive content |

## Product status

**Generalization in progress.** The existing branded implementation is being refactored into configurable product modules and reusable tenant deployments.

See [`PRODUCT_STRATEGY.md`](./PRODUCT_STRATEGY.md) for the product direction.

## Security

Review [`SECURITY.md`](./SECURITY.md) before publishing or deploying a tenant implementation.
