# certmate-tools

[![CI](https://github.com/fabriziosalmi/certmate-tools/actions/workflows/ci.yml/badge.svg)](https://github.com/fabriziosalmi/certmate-tools/actions/workflows/ci.yml)
[![CodeQL](https://github.com/fabriziosalmi/certmate-tools/actions/workflows/codeql.yml/badge.svg)](https://github.com/fabriziosalmi/certmate-tools/actions/workflows/codeql.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/fabriziosalmi/certmate-tools/badge)](https://scorecard.dev/viewer/?uri=github.com/fabriziosalmi/certmate-tools)

Free online tools for TLS, SSL certificates, ACME, domain and DNS. Privacy-first, client-side, zero upload.

Companion to [CertMate](https://github.com/fabriziosalmi/certmate), open-source SSL certificate management.

## Ecosystem

Part of the [CertMate](https://github.com/fabriziosalmi/certmate) ecosystem:

- **[CertMate](https://github.com/fabriziosalmi/certmate)**: open-source SSL certificate management (API + UI).
- **[certmate-agent](https://github.com/fabriziosalmi/certmate-agent)**: documentation assistant for CertMate: a local LLM that answers from its docs. It does not connect to a running CertMate instance.
- **[nis2-public](https://github.com/fabriziosalmi/nis2-public)**: NIS2 continuous posture management and remediation.

**Enterprise / high-scale**: multi-tenant, mTLS, white-label and NIS2-aligned deployments are available through *CertMate-ng* (source-available, BSL 1.1, EU-built). Contact **fabrizio.salmi@gmail.com**.

## Security

See the full policy and operational hardening checklist in [SECURITY.md](./SECURITY.md).

## Local development

```bash
npm install
npm run dev
```

Open [http://localhost:4321](http://localhost:4321).

## Stack

- Astro 7 (SSG, file-based routing, one URL per tool)
- Tailwind v4 (CSS-first, Oxide engine)
- TypeScript strict
- `@peculiar/x509` + Web Crypto API for client-side X.509 parsing

## Project layout

```
src/
  layouts/        shared page shells
  components/     Header, Footer, Tool primitives
  pages/          one folder per tool (= one URL = one keyword)
  lib/            client-side parsers and crypto helpers
  data/           tool registry + external curated links
  styles/         global.css with Tailwind import + design tokens
```

## Adding a new tool

1. Create `src/pages/<tool-slug>/index.astro`
2. Register it in `src/data/tools.ts`
3. Use `Layout.astro` and existing components: keep the "above-the-fold" + "no upload" pattern.
