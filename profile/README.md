**[PolicyEngine](https://policyengine.org)** is a nonprofit with the mission to **compute the impact of public policy for the world.**

## What we do

Our free, open-source software models the tax and benefit systems in the US and UK, using our microsimulation framework based on [OpenFisca](https://openfisca.org). We enhance representative survey microdata for macroeconomic analysis and make everything available as Python packages, APIs, or web apps.

The PolicyEngine web app lets users design custom tax-benefit reforms and see how they would affect the population (budget, poverty, and inequality) and individual households (net income and marginal tax rates). Users can also estimate their tax liability and benefit eligibility under current law.

## Highlights

- **Government use**: The data science team at No 10 Downing Street [built its microsimulation package on PolicyEngine](https://www.policyengine.org/uk/research/policyengine-10-downing-street)
- **NBER partnership**: We're building an [open-source TAXSIM emulator](https://policyengine.org/us/research/policyengine-nber-mou-taxsim) in collaboration with the National Bureau of Economic Research
- **Atlanta Fed partnership**: We're integrating the [Policy Rules Database](https://policyengine.org/us/research/policyengine-atlanta-fed-mou-prd) for multi-model validation across tax and benefit programs
- **State coverage**: We model income taxes for all 50 US states plus DC, along with major federal and state benefit programs
- **AI-powered explanations**: Our [AI system](https://policyengine.org/uk/research/uk-household-ai) translates complex tax and benefit calculations into plain language

## Core repositories

We welcome contributions to our repositories, especially our core ones:

**Start here**
- [`policyengine.py`](https://github.com/PolicyEngine/policyengine.py) — Python package that runs the US and UK models on your own computer, for one household or a whole population

**Country models**
- [`policyengine-us`](https://github.com/PolicyEngine/policyengine-us) — US tax-benefit microsimulation model (Python)
- [`policyengine-uk`](https://github.com/PolicyEngine/policyengine-uk) — UK tax-benefit microsimulation model (Python)
- [`policyengine-canada`](https://github.com/PolicyEngine/policyengine-canada) — Canada tax-benefit microsimulation model (Python)

**Infrastructure**
- [`policyengine-core`](https://github.com/PolicyEngine/policyengine-core) — Microsimulation framework (Python)
- [`policyengine-app-v2`](https://github.com/PolicyEngine/policyengine-app-v2) — Web application (React)
- [`policyengine-api`](https://github.com/PolicyEngine/policyengine-api) — REST API (Python)

**Data and validation**
- [`microcosm`](https://github.com/PolicyEngine/microcosm) — Builds PolicyEngine's default US and UK microdata from survey records, with imputed variables and weights calibrated to official statistics
- [`policyengine-uk-data`](https://github.com/PolicyEngine/policyengine-uk-data) — Enhanced UK microdata with local area estimates
- [`policyengine-taxsim`](https://github.com/PolicyEngine/policyengine-taxsim) — NBER TAXSIM emulator

**Utilities**
- [`microdf`](https://github.com/PolicyEngine/microdf) — Weighted pandas DataFrames for survey microdata analysis

## Supported by

[Arnold Ventures](https://www.arnoldventures.org/) • [Nuffield Foundation](https://www.nuffieldfoundation.org/) • [NEO Philanthropy](https://neophilanthropy.org/) • [Gerald Huff Fund for Humanity](https://fundforhumanity.org/) • [PSL Foundation](http://psl-foundation.org)

## Learn more

- [policyengine.org](https://policyengine.org) — Try our calculator
- [Research](https://policyengine.org/us/research) — Policy analysis and blog posts
- [API documentation](https://policyengine.org/us/api) — Build with our API
- [Contact](mailto:hello@policyengine.org) — Get in touch
