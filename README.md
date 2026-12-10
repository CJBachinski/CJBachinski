# Chris Bachinski

Accounting graduate (DeSales University, December 2026). I build and test AI agents for finance work: reconciliations, credit analysis, reading filings.

## Projects

- **[bank-rec-agent](https://github.com/CJBachinski/bank-rec-agent)**: an agent that reconciles bank activity to the cash ledger, with a separate verifier that checks every match before anything is cleared. 20 trap cases, 0 errors in 60 trials. Synthetic data.
- **[affirm-abs-credit](https://github.com/CJBachinski/affirm-abs-credit)**: a credit analysis of Affirm Asset Securitization Trust 2026-X2 from public documents. The cash-flow model is built twice, in Python and in Excel, and the two agree to the cent. A filing monitor reads Affirm's 10-Q and rejects any figure it cannot quote. Not a credit rating.
- **[instruction-tracker](https://github.com/CJBachinski/instruction-tracker)**: a web app for a library instruction team to manage session requests, scheduling and statistics. There is a [live demo](https://cjbachinski.github.io/instruction-tracker/) with sample data; it is not yet connected to the library's SharePoint.
- **[real-estate-desk-demo](https://github.com/CJBachinski/real-estate-desk-demo)**: a [one-page demo](https://cjbachinski.github.io/real-estate-desk-demo/) of an AI real estate desk that tests every home for sale against five investment strategies and emails a ranked brief. All data on the page is made up; the real system is private.

## How I work

I build with Claude Code. In the two agent repos the tests run without an API key, and CI fails if a number in the README stops matching the saved results.
