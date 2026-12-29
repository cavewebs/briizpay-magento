# Changelog

Notable changes to BriizPay Pay by Bank for Magento 2.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this module uses [semantic versioning](https://semver.org/spec/v2.0.0.html).

Packagist reads the version from the git tag, and `composer.json` carries the
same number because the Adobe Commerce Marketplace requires it. Set `version`,
merge, then tag `vX.Y.Z` on that commit.

## [Unreleased]

## [2.0.2] - 2026-12-29

### Changed

- First-run admin copy no longer describes BriizPay as a flat fee rather than a
  percentage. There is no monthly fee. The per-payment rate is a percentage of
  the payment.
- `composer.json` `license` is an array (`OSL-3.0`) and `version` is 2.0.2, as
  the Commerce Marketplace package check expects. Tests, GitHub workflows and
  phpcs/phpstan/phpunit config are listed under `archive.exclude` so
  `composer archive` produces a zip with `composer.json` at the root and no
  development files.
- Development coding-standard constraint is `magento/magento-coding-standard`
  `^42.0` (PHP 8.4 and 8.5). CI uses the same constraint and registers
  `magento/php-compatibility-fork` (the path v31 used no longer exists).
  `composer eqp-phpcs` runs the Magento2 standard the way the Extension
  Quality Program does.

## [2.0.1] - 2026-11-18

### Fixed

- `bin/magento setup:di:compile` failed on Magento 2.4.8 and 2.4.9 because
  `etc/di.xml` preferred the SDK class `BriizPay\Sdk\Webhook\WebhookSignature`,
  which is not a Magento module class. Stores in production mode could not
  install 2.0.0. The preference now points at a module adapter that implements
  the SDK interface and delegates to `WebhookSignature`.

## [2.0.0] - 2026-11-10

### Changed

- PHP 8.4 is the minimum. CI runs on 8.4 and 8.5.
- The arithmetic helpers (pence conversion, the pay by bank discount, the
  receipt lines, and the document items total) are injectable Magento services
  behind interfaces, wired in `etc/di.xml`, so Magento plugins can intercept
  them.
- `DiscountCalculator::isPaidByBank()` is an instance method on the same
  service the totals already use.
- The BriizPay API client is a Magento wrapper around the PHP SDK
  (`briizpay/briizpay-php`). Calls use typed DTOs. Magento keys stay
  store-scoped; the SDK Config is immutable, so each key gets its own client.
  Magento Curl is the PSR-18 transport, with the same 20s timeout as before.
  Webhook signatures go through the SDK verifier. Composer requires
  `briizpay/briizpay-php:^0.1`. The GitHub VCS repository stays until that
  package is on Packagist; drop it then.

### Added

- BriizPay's transaction ID is stored on the Magento payment (`last_trans_id`),
  as a capture in Sales > Transactions (`txn_id`), and as an order comment.
  A missing id still marks the order paid. A second notification for the same
  payment does not add a duplicate transaction or comment. Credit memos use
  that id as the parent transaction.

### Added

- PHPUnit tests under `Test/Unit`, runnable by `bin/magento dev:tests:run unit`
  or `composer test`. They replace a hand-rolled runner whose checks nobody
  else's tooling could find.
- `phpcs.xml` for the Magento coding standard, clean with no errors and no
  warnings, and `phpstan.neon.dist` at level 6 with no errors. Both are
  runnable by a composer script, and every exclusion in either names its
  reason.
- A GitHub Actions workflow running the coding standard and the tests on every
  push and pull request, against each supported PHP version. Static analysis
  needs Magento's own classes and therefore credentials, so it runs in a store
  and README.md gives the command.
- `i18n/en_US.csv`, so every string the module shows can be translated. They
  were marked translatable and had nowhere to be translated to.
- `LICENSE.txt`, naming the OSL-3.0 terms `composer.json` already declared.
- `@api` annotations on the classes another module may extend, marking what is
  safe to depend on.

### Changed

- The admin introduction and webhook panels are `.phtml` templates with the
  admin's own CSS classes, instead of HTML built by string concatenation with
  inline styles. They can now be overridden by a theme like any other block.
- `composer.json` declares every Magento module the code imports.
  `Magento_Backend`, `Magento_Config` and `Magento_Store` were used and not
  required, which a minimal install can resolve without.
- `etc/module.xml` sequences the same set, so this module always loads after
  the ones it extends.
- Translatable strings are literals again. `__()` on a variable or on a
  concatenation is invisible to Magento's extractor, so the discount label and
  the whole first-run introduction were shipping in English whatever the
  store's locale. A test now fails if a string is added without an entry.

- Refunds are reported to BriizPay. A credit memo raised in the store's own
  screen now tells BriizPay, which records the refund against the payment so
  the two sets of books agree. The module still does not process refunds and
  `can_refund` stays 0: an online Refund button would move no money on the
  Open Banking rail while telling the admin it had.

### Not done, and why

- **A per-module ACL resource.** `<resource>` is valid on a `<section>`, and
  this module's settings are a `<group>` inside Magento's own `payment`
  section, which is where a payment method belongs. Magento refuses the
  configuration outright if a group names one. Granting a role access to the
  BriizPay settings alone would mean moving them out of the payment section,
  which is worse for the merchant who goes looking for them.

## [1.2.0] - 2026-10

### Added

- A first-run introduction in the configuration section explaining what the
  store gains and how to connect, which disappears once a key is saved.
- Sandbox API keys route to the sandbox API, so a store can test without
  touching live money.

### Changed

- Onboarding copy brought in line with the standing claims rules: no "no
  transaction fees", no "no chargebacks", and settlement described as usually
  within seconds.

## [1.1.1] - 2026-09

### Added

- UK bank logos beside the method name at checkout, so a shopper recognises
  what pay by bank means before choosing it.

## [1.1.0] - 2026-09

### Added

- An optional pay by bank discount, calculated and enforced on the server, with
  matching lines on the invoice, the credit memo and the printed documents.

## [1.0.1] - 2026-08

### Added

- Order lines sent with the payment, so the receipt lists what was bought.
  Gift card and store credit appear as their own named lines, and the lines
  balance to the grand total.

## [1.0.0] - 2026-08

### Added

- Pay by bank at checkout: the payment method, the redirect, the return, and
  the signed `payment_request.paid` webhook that marks an order paid.
- Webhook events recorded by plain insert, with a duplicate key treated as the
  repeat delivery it is.
