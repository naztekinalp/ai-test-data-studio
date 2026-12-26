# AI Test Data Studio

> Generate realistic, boundary-aware, and risk-focused test data. Less noise, better coverage.

![AI Test Data Studio](https://img.shields.io/badge/AI-assisted-blueviolet)
![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)

**AI Test Data Studio** helps QA teams and developers generate high-quality test data that actually matters — including edge cases, boundary values, and risk-focused scenarios.

Built for teams practicing **AI-native quality engineering**.

---

## Why this exists

Good test data is hard. Random generators produce noise. Manual data is slow and biased. AI Test Data Studio sits in between: it uses structured prompts and rules to produce realistic, purposeful data.

## Key Features

- **Realistic data** for common domains (user, payment, address, product)
- **Boundary values** (min, max, just below, just above)
- **Negative & edge cases** out of the box
- **Risk-focused sets** (what is most likely to break)
- **Multiple formats**: JSON, CSV, SQL, Gherkin examples
- **Prompt library** ready for Claude Code / ChatGPT
- TypeScript generators with clear structure

## Quick Start

```bash
npm install
npm run generate -- --type user --count 10
```

Or open the demo:

```bash
open index.html
```

## Examples

| Type | Output |
|------|--------|
| User | Realistic names, emails, phones with invalid variants |
| Payment | Valid cards + edge cases (expired, wrong CVV, high amount) |
| Address | International formats + incomplete addresses |

See `/examples` for full samples.

## Prompt Library

Ready-to-use prompts in `/prompts`:
- Generate boundary data for a field
- Create risk-focused test data for a feature
- Turn a user story into data sets

Works well with Claude Code and other AI assistants.

## Project Structure

```
src/
  generators/     # TypeScript data generators
prompts/          # AI prompts
examples/         # Sample outputs
docs/             # How-to and patterns
```

## Roadmap

- [ ] More domains (healthcare, finance, e-commerce)
- [ ] Integration with Playwright fixtures
- [ ] Schema-aware generation (OpenAPI / JSON Schema)
- [ ] Web UI for non-technical users
- [ ] Team sharing of data sets

## Who it's for

- QA Leads who want better test data without the noise
- Automation engineers building reliable fixtures
- Teams adopting AI-assisted testing workflows

---

**Built by Naz Tekinalp** — QA Lead & Project Manager focused on AI-native quality engineering.
