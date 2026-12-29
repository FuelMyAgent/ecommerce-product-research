# Changelog

## 1.2.4 (2026-12-29)

- Daraz costs less than this plugin said: USD 0.0015 per product and USD 0.005 per run, not USD 0.0056 and USD 0.006. 10 products cost about USD 0.02 instead of USD 0.06. The price on Apify fell on 2026-12-11.
- Every other price was read again on Apify on 2026-12-29 and has not changed.
- The reference file now gives the right discount on paid Apify plans: 2.5 to 20 percent less per row, 12.5 to 50 percent for AliExpress, and no discount on ten of the seventeen start fees.

## 1.2.3 (2026-12-28)

- The README and every skill now say who is paid: the author of this plugin publishes the paid Actors on Apify and is paid for every run.
- Hermes Agent: the README installs the plugin by its catalog name, which gives you the version reviewed for the Hermes catalog.

## 1.2.2 (2026-12-23)

- Every FuelMyAgent plugin now installs from one marketplace, `FuelMyAgent/fuelmyagent`. In Claude Code it takes one command: `claude plugin install ecommerce-product-research --marketplace FuelMyAgent/fuelmyagent`. The README has the new steps for the Claude app (a link opens it with the marketplace filled in), Codex, GitHub Copilot CLI, Factory Droid and Augment too. A plugin installed as `ecommerce-product-research@imzlab-ecommerce-research` keeps working and updating. To switch, first run `claude plugin marketplace remove imzlab-ecommerce-research`, which removes that copy, and then the new command. The server may ask you to sign in to Apify again.
- The skills, the agent and the manifests now name FuelMyAgent as the publisher everywhere.
- Corrected install commands in the README: Grok Build needs `--trust` and installs nothing without it, Qwen Code no longer asks you to pick the plugin from a list, and Factory Droid gets the marketplace name it knows. Hermes Agent now installs and enables the plugin with one command.

## 1.2.1 (2026-12-17)

- The repository moved to the FuelMyAgent organization: https://github.com/FuelMyAgent/ecommerce-product-research. GitHub redirects the old afzalbuilds address, so existing installs and clones keep working. The install commands in the README now use `FuelMyAgent/ecommerce-product-research`. The marketplace name is unchanged, so the install id is still `ecommerce-product-research@imzlab-ecommerce-research`.
- The author and contact in every manifest are now FuelMyAgent, info@fuelmyagent.com and https://fuelmyagent.com, and the privacy, terms and support links point to fuelmyagent.com.

## 1.2.0 (2026-12-11)

- Added six sources: Lowe's and Menards (store price, stock and aisle, and the Menards 11% rebate), Magazine Luiza for Brazil, Rakuten Ichiba for Japan, Daraz for Pakistan, Bangladesh, Sri Lanka and Nepal, and Wildberries.
- Price checks compare Lowe's and Menards next to Walmart and Target when a store number is given, and the `price-monitor` agent can snapshot Lowe's, Menards, Magazine Luiza and Daraz.
- Checked every Actor's inputs, limits and prices against its live Apify listing. Updated eBay (seller fields need `includeSellerDetails`, new run outcomes, longer run time), Target (pickup needs `storeId`), Alibaba (rating, review count and supplier revenue fields) and the Amazon `currency` input.
- Skills now point at shared reference files with explicit relative paths.
- If the plugin was connected before this version, disconnect and reconnect the `ecommerce-research` server once so the new tools appear.

## 1.1.0 (2026-11-25)

- Added MercadoLibre for Latin America.

## 1.0.0 (2026-11-25)

- First release: Amazon, Walmart, Target, eBay, Google Shopping, Shopify stores, TikTok Shop, Lazada, AliExpress and Alibaba, with five skills, three commands and the `price-monitor` agent.
