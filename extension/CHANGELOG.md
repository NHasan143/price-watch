# Changelog

All notable changes to the PriceWatch Chrome extension. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/). Each version is released by pushing the tag `extension-v<version>`.

## [0.1.1] - 2026-12-06

### Added

- A clear message when guests have added too many products from one network in the last hour. It says how
  many minutes to wait, and the Add button stays so you can try again then. Signing up removes the limit.

### Changed

These come from the PriceWatch backend the extension talks to, so you will see them once you run its latest
version.

- Guests can add up to 20 products per hour from one network address. Adds from the extension and the web app
  count together, and attempts that fail count too. The 10-product guest shelf limit is unchanged.
- Product pages on local or private network addresses (such as `localhost` or `192.168.x.x`) are refused.
  Public shop pages are not affected. To try PriceWatch against a test shop on your own machine, set
  `pricewatch.scraper.allow-private-addresses=true` in the backend, and only there.

## [0.1.0] - 2026-10-18

First test build.

### Added

- Click the toolbar icon on a product page to see its name, photo and price, read the same way PriceWatch
  reads shops: structured data (JSON-LD, microdata, meta tags), Amazon's price block, then the price shown
  after the title.
- A suggested target 10% below today's price, with 5, 10, 15 and 20% presets, and one click to add the
  product to your shelf.
- Products already on your shelf show your saved target instead.
- Shares your guest shelf with the PriceWatch web app.
- Clear messages for pages without a price, pages Chrome does not let extensions read, shops that block
  price checks, the guest product limit, and PriceWatch not running.

[0.1.1]: https://github.com/NHasan143/price-watch/releases/tag/extension-v0.1.1
[0.1.0]: https://github.com/NHasan143/price-watch/releases/tag/extension-v0.1.0
