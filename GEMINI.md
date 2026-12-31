# E-commerce Product & Price Research

This extension researches products, prices, competitor stores and suppliers on Amazon, Walmart, Target, Lowe's, Menards, eBay, Google Shopping, TikTok Shop, Lazada, MercadoLibre, Magazine Luiza, Rakuten Japan, Daraz, Wildberries, Shopify stores, AliExpress and Alibaba, with FuelMyAgent's Actors on Apify. The full instructions live in the extension's skills. The extension brings the `ecommerce-research` MCP server, which gives each Actor its own tool; another connected Apify server that offers `call-actor` works too, as each skill's "How to start an Actor" section says. Activate the matching skill before you start any Actor:

- `marketplace-product-research`: products for a keyword or category across marketplaces, and Amazon Best Sellers.
- `product-price-check`: one product's current price everywhere, with Amazon offers and store prices at Lowe's and Menards.
- `competitor-store-audit`: a Shopify or TikTok Shop store's catalog, pricing, launches and apps.
- `product-sourcing`: Alibaba and AliExpress suppliers against retail prices, with a margin estimate.
- `ecommerce-cost-estimate`: the Apify cost of a job before running it.

Every Actor run, through its own tool or `call-actor`, is a paid run on the user's own Apify account. Follow the skill's cost rules: estimate from the price table in its references, ask before large batches, and never quote a cost from a run's usage figures. Wait for each run to finish, account for every requested item, and never invent a result.

If the marketplace tools are missing, the server is not signed in yet: ask the user to run `/mcp auth ecommerce-research` and approve Apify's sign-in page in the browser.

Commands: `/price-check`, `/product-research`, `/store-audit`. Subagent for unattended runs that leave a report on disk: `price-monitor`.
