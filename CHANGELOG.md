# Changelog

All notable changes to `ms_features` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.3] - 2026-12-13

### Added

- TYPO3 v14 extension metadata in `composer.json`: the description is prefixed with the extension title ("Features - …"), which TYPO3 v14 uses as the extension title, and `extra.typo3/cms` now carries `version` and `Package.providesPackages`, replacing the deprecated `ext_emconf.php` data.

### Changed

- GitHub Actions CI aligned with `typo3-mcp-server`: PHPStan now runs as a matrix over PHP 8.3/8.4 × TYPO3 13.4/14.3, and a Composer dependency audit and a PHPUnit coverage summary job were added alongside PHPCS and the PHPUnit matrix.
- Development dependencies (PHPStan and its extensions, PHPUnit, ShipMonk rules, Slevomat coding standard) updated to their newest versions installable on PHP 8.3.

### Fixed

- `ext_emconf.php` and `composer.json` (`extra.typo3/cms.version`) declare version 1.0.2, matching the latest release; they still said 1.0.0.

### Security

- Minimum TYPO3 version raised from 13.4.24 / 14.2.0 to 13.4.40 / 14.3.12, because TYPO3 13.4.39 / 14.3.11 and older are affected by published security advisories (latest batch 2026-11-17, e.g. CVE-2026-125161).

## [1.0.2] - 2026-05-19

### Fixed

- `marekskopal/typo3-pricing` is now an optional dependency of the `MsFeaturesPricing` Set. Previously, sites without `typo3-pricing` installed logged "Site set 'marekskopal/typo3-features-pricing' is disabled: Missing dependency 'marekskopal/typo3-pricing'". The override is still ordered after `typo3-pricing` when it is present.

## [1.0.1] - 2026-05-07

### Added

- GitHub Actions CI running PHPStan on PHP 8.3/8.4, PHPCS, and PHPUnit on PHP 8.3/8.4 against TYPO3 ^13.4 and ^14.2.
- `.gitattributes` excluding development files from distribution archives.

### Fixed

- The `ms_pricing` partial override broke site rendering on TYPO3 v14, because `extensionLoaded()` is not available in v14's Expression Language. The override now lives in a dedicated **Features (Pricing override)** Set (`marekskopal/typo3-features-pricing`) that depends on `marekskopal/typo3-features` and `marekskopal/typo3-pricing` — include this Set in your site to activate the override.

## [1.0.0] - 2026-04-07

Initial release of the Features extension for TYPO3.

### Added

- **Features** content element plugin (`FeatureController::list`) rendering features as a responsive, pure-CSS card grid (1 to 3+ columns), without JavaScript.
- `Feature` domain model with title, subtitle, plain-text perex, RTE description, multiple images (the first is used as the card's main image) and a *topped* flag that highlights the card and sorts it first; TCA, icon and `FeatureRepository` included.
- FlexForm options: **Ordering** (topped + sorting, sorting, UID, alphabetically), **Filter** (show all or only topped features) and **Template layout**, with layouts registered via Page TSconfig (`tx_msfeatures.templateLayouts`) or `$GLOBALS['TYPO3_CONF_VARS']['EXT']['ms_features']['templateLayouts']`.
- Optional integration with `ms_pricing` (`marekskopal/typo3-pricing`, suggested dependency): a **Linked Feature** field on pricing table features, a `LinkedFeatureViewHelper`, and an overridden pricing `Feature/Row` partial that shows the linked feature's title.
- TypoScript Site Set **Features** with overridable template, partial and layout paths and a minimal stylesheet.
- Language labels in English, Czech and German.
- Unit tests for the `Feature` model.

### Requirements

- PHP 8.3 or newer.
- TYPO3 13.4 or 14.2+.

[1.0.3]: https://github.com/marekskopal/typo3-features/releases/tag/v1.0.3
[1.0.2]: https://github.com/marekskopal/typo3-features/releases/tag/v1.0.2
[1.0.1]: https://github.com/marekskopal/typo3-features/releases/tag/v1.0.1
[1.0.0]: https://github.com/marekskopal/typo3-features/releases/tag/v1.0.0
