# Website Brand Kit (Apify)

Product page: https://xsi-hq.github.io/paid-apify-catalog/website-brand-kit/

GitHub Action that runs the public Apify Actor [xsi/website-brand-kit](https://apify.com/xsi/website-brand-kit) and writes the dataset rows to results.json.

The Actor is paid per event on Apify and is billed to the Apify account whose token you provide. No Base USDC wallet is needed.

## Usage

~~~yaml
name: Run Website Brand Kit
on:
  workflow_dispatch:

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - id: result
        uses: xsi-hq/website-brand-kit-action@v1
        with:
          apify-token: ${{ secrets.APIFY_TOKEN }}
          urls: |
            stripe.com
          max-charge-usd: '0.50'
      - uses: actions/upload-artifact@v4
        with:
          name: brand-kit
          path: brand-kit
~~~

Store your Apify API token as a repository secret named APIFY_TOKEN (Settings, Secrets and variables, Actions). You can create a free Apify account and copy the token from Apify Console, Settings, API & Integrations.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| apify-token | yes |  | Apify API token of the account that runs and pays for the Actor (pay per event on Apify). |
| urls | yes |  | Domains or full URLs, one per line. Up to 5000 per run. |
| output-dir | no | brand-kit | Directory where results.json is written. |
| include-stylesheets | no | true | If true, read linked CSS files. Schema default is true. |
| download-assets | no | false | If true, save the best logo and icon in the run key-value store. Schema default is false. |
| max-charge-usd | no | 1 | Maximum amount in USD the Actor run may charge to the Apify account, at least 0.01. Sent as maxTotalChargeUsd. |
| timeout-seconds | no | 600 | Maximum time to wait for the Actor run, from 30 to 3600 seconds. |

## Outputs

| Output | Description |
|---|---|
| row-count | Number of dataset rows written to results.json. |
| error-count | Number of dataset rows that carry an error. |
| results-json | Path of results.json. |
| output-dir | Directory containing the result files. |

## Price

Pricing is set by the Actor on Apify and can change: see the [pricing page](https://apify.com/xsi/website-brand-kit/pricing). On the FREE plan, read from the public Apify API on 2026-12-25, one extracted brand kit costs $0.001. max-charge-usd caps what one run can charge.

## Links

- Actor on the Apify Store: https://apify.com/xsi/website-brand-kit
- Apify MCP tool for AI agents: https://mcp.apify.com?tools=xsi/website-brand-kit
- XSI-Ai: https://xsi-ai.com

## n8n workflow

Importable n8n workflow: [n8n/website-brand-kit-n8n.json](n8n/website-brand-kit-n8n.json). It calls the public paid Apify Actor [xsi/website-brand-kit](https://apify.com/xsi/website-brand-kit) at `https://api.apify.com/v2/acts/xsi~website-brand-kit/run-sync-get-dataset-items` with a `maxTotalChargeUsd` cap. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required. This file is not an n8n library listing.

## Make blueprint

Importable Make blueprint: [make/website-brand-kit-make.json](make/website-brand-kit-make.json). In the Make Scenario Builder, open the three dots menu, choose Import blueprint, and select this file. It uses the Make HTTP module to call the public paid Apify Actor [xsi/website-brand-kit](https://apify.com/xsi/website-brand-kit) at `https://api.apify.com/v2/acts/xsi~website-brand-kit/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## Activepieces flow

Importable Activepieces flow: [activepieces/website-brand-kit-activepieces.json](activepieces/website-brand-kit-activepieces.json). In Activepieces, open Automations, choose Import Flow, and select this file. It uses the Activepieces HTTP piece to POST to the public paid Apify Actor [xsi/website-brand-kit](https://apify.com/xsi/website-brand-kit) at `https://api.apify.com/v2/acts/xsi~website-brand-kit/run-sync-get-dataset-items` with `maxTotalChargeUsd=1`. Replace `YOUR_APIFY_TOKEN` in the Authorization header with your own Apify API token. The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required.

## License

MIT
