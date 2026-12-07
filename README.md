# Breakeven

**Rent or buy in the UAE?** Breakeven compares both options on true net cost, not just the mortgage payment. It includes transfer and agent fees, service charges, what it costs to sell again, and the return you give up on the cash you tie up in a property.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vitest](https://img.shields.io/badge/Tested_with-Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Languages](https://img.shields.io/badge/Languages-English_%7C_%D8%A7%D9%84%D8%B9%D8%B1%D8%A8%D9%8A%D8%A9-444444?style=flat-square)

<!-- Add a screenshot: save it as assets/screenshot.png in this repo, then uncomment:
![Breakeven screenshot](assets/screenshot.png)
-->
<!-- Add the live link once deployed, then uncomment:
**Live demo:** https://YOUR-DEPLOYMENT-URL
-->

## What it does

You enter a property and a rental alternative. Breakeven works out, year by year, what each choice has cost you if you exit in that year, and tells you when buying starts to win.

- **Net-cost comparison.** Both sides are measured as cumulative net cost at the end of each year, assuming you exit that year: the buyer sells, the renter moves out. Lower is better.
- **Breakeven year.** The first year buying costs less than renting, or "never in horizon" if it doesn't get there.
- **Plain-language verdict.** Buying wins, renting wins, or "too close to call" when the two land within 2% of each other.
- **Emirate presets.** Dubai and Abu Dhabi statutory fee defaults, one click each. Editing a fee by hand switches the preset off so you can see your numbers are no longer the statutory ones.
- **Simple and Advanced modes.** Start with the core inputs; open the rest (21 parameters in total) when you want to tune them.
- **English and Arabic.** The page switches to right-to-left in Arabic, and every string, including the verdict headline, is written in both languages.
- **Shareable scenarios.** The inputs live in the URL, so a link reproduces your exact scenario.
- **Year-by-year table and chart.** Mortgage, service charge, upkeep, loan left, home value, selling costs and net cost for both sides.
- **Reality checks.** Non-blocking warnings when an input breaks UAE lending rules (minimum down payment, 25-year maximum tenure). You can still type anything.

## Example

Default scenario: a Dubai 2-bed, AED 2,000,000, 1,200 sqft, 20% down, 4.5% over 25 years, renting an equivalent home for AED 130,000 a year, compared over 10 years.

| | Buy | Rent |
|---|---|---|
| Monthly cost in year 1 | AED 11,552 | AED 11,393 |
| Upfront costs | AED 136,290 in fees, plus the down payment | AED 6,500 refundable deposit |
| Net cost after 10 years | AED 510,333 | AED 1,384,853 |

**Result:** buying beats renting after 3 years, and ends about AED 875k ahead at year 10.

That result leans heavily on the default assumptions (3% yearly appreciation, 5% yearly rent increases, 5% return on the renter's invested cash). These are inputs, not forecasts. Change them and the answer can flip, which is the point of the tool.

## How the maths works

**Buying** = cash out, minus what you get back when you sell.

- Cash out: down payment, upfront fees, mortgage payments, service charge (compounding yearly) and a maintenance reserve.
- Upfront fees: land department transfer fee, mortgage registration (0.25% of the loan plus a flat AED 290), buyer's agent fee plus 5% VAT, and other costs.
- Net sale proceeds: appreciated home value, minus the outstanding loan, minus the selling agent's fee plus VAT, minus the early settlement penalty.

**Renting** = cash out, minus the investment gains on the money you didn't sink into the property.

- Cash out: rent, the municipality housing fee collected through DEWA bills, and Ejari registration.
- The renter invests what the buyer would have put into the down payment and upfront fees, plus any yearly cash left over compared with owning, at your chosen return.
- The refundable security deposit is never counted as a cost, but it is excluded from the invested amount, so the renter loses the return on it.

### Fee defaults

| Item | Dubai | Abu Dhabi |
|---|---|---|
| Transfer fee | 4% of price | 2% of price |
| Housing fee on rent | 5% | 3% |
| Ejari registration | AED 220 / year | none |
| Mortgage registration | 0.25% of loan + AED 290 | same |
| Buyer's agent | 2% + 5% VAT | same |
| Selling agent | 2% + 5% VAT | same |
| Early mortgage settlement | 1% of balance, capped at AED 10,000 | same |
| Minimum down payment | 20% (25% above AED 5M) | same |
| Maximum mortgage tenure | 25 years | same |

Every figure is editable. The "same" entries are the app's defaults for both presets; only the transfer fee, housing fee and Ejari change between them.

## Getting started

You need Node.js 20 or newer (the tests were run on Node 22).

```bash
git clone https://github.com/chason2007/breakeven.git
cd breakeven
npm install
npm run dev
```

Then open <http://localhost:3000>.

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Serve the production build |
| `npm test` | Run the Vitest suites once |
| `npm run test:watch` | Re-run tests as you edit |
| `npm run lint` | Lint with ESLint |

### Share a scenario

The app writes only the inputs that differ from the defaults into the query string, so links stay short. For example, a AED 1.5M property with AED 100k yearly rent looks like this:

```
https://YOUR-DEPLOYMENT-URL/?pp=1500000&ar=100000
```

## Project structure

```
src/
├── app/           Server shell (layout, page)
├── components/    Calculator (state owner), InputPanel, DecisionPanel,
│                  CostChart, YearTable, Methodology, ShareButton
├── context/       Language + text direction (English / Arabic)
└── lib/
    ├── calc.ts      Financial engine: amortisation, fees, yearly net cost, breakeven
    ├── verdict.ts   Turns a result into the headline (both languages)
    ├── presets.ts   Dubai / Abu Dhabi fee presets
    ├── validate.ts  Non-blocking UAE rule checks
    ├── urlState.ts  Query-string encode / decode for shared links
    ├── defaults.ts  Default inputs
    └── i18n.ts      All user-facing copy in English and Arabic
```

The calculation engine in `calc.ts` is pure TypeScript with no UI imports, so it can be tested on its own. The Vitest suites cover the calculation engine, URL state, validation and verdict logic.

## Limitations

- **It's a model, not a forecast.** Appreciation, rent growth and investment return are whatever you enter.
- **One fixed mortgage rate** for the whole tenure. It doesn't model rate resets or variable-rate loans.
- **Future cash isn't discounted** and there's no tax on the renter's investment returns.
- **Exit is assumed at the end of each year,** so every year's comparison answers "what if I left now?".
- **Fee rates follow published UAE norms and Central Bank rules, but they change.** Check current rates with your bank, DLD or ADREC before committing.

This is an analytical tool, not financial advice.

## Built with

[Next.js](https://nextjs.org) (App Router) · [React](https://react.dev) · [TypeScript](https://www.typescriptlang.org) · [Tailwind CSS](https://tailwindcss.com) · [Recharts](https://recharts.org) · [Vitest](https://vitest.dev)
