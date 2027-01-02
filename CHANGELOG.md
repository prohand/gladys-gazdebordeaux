# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

### Changed

- Electricity contract templates: default prices of the official 2027-01-01 Gaz de Bordeaux grid (novafixe-elec-base, novafixe-elec-peak-off-peak, novaflex-elec-base, novaflex-elec-peak-off-peak).

## [1.1.9] - 2026-12-27

### Fixed

- Memory growth: the date formatters are now reused instead of being created again for every date, which could fill the memory of the container over time.

## [1.1.8] - 2026-12-22

### Fixed

- An error of Gladys right after the connection (restart, too many requests) no
  longer stops the integration.

## [1.1.7] - 2026-12-03

### Changed

- Electricity contract templates: NovaFixe Bonus Élec is no longer sold by Gaz de Bordeaux since December 2026. Its two templates stay, with the prices of its last grid (2026-11-01), for the contracts signed before; their description and the docs say so.
- Electricity contract templates: default prices of the official 2026-12-01 Gaz de Bordeaux grid (novafixe-elec-base, novafixe-elec-peak-off-peak, novaflex-elec-base, novaflex-elec-peak-off-peak).

## [1.1.6] - 2026-12-03

- Maintenance release, no functional change.

## [1.1.5] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [1.1.4] - 2026-11-16

- Maintenance release, no functional change.

## [1.1.3] - 2026-11-02

### Changed

- Electricity contract templates: default prices of the official 2026-11-01 Gaz de Bordeaux grid (novafixe-elec-base, novafixe-elec-peak-off-peak, novafixe-bonus-elec-base, novafixe-bonus-elec-peak-off-peak, novaflex-elec-base, novaflex-elec-peak-off-peak).

## [1.1.2] - 2026-10-31

### Fixed

- Widget: each bar of the 30-day chart now sits on its own date. The date
  labels fell between two bars and the bar under "26 Oct" was the one of the
  25th, so the last days looked shifted by one day compared with the website.
- Widget: the two "Last day" tiles are labelled with the date of that day
  ("Thu 29 Oct", "Cost Thu 29 Oct"). The website publishes a day one to three
  days late, and "Last day" read as yesterday.

## [1.1.1] - 2026-10-28

### Changed

- Widget: when the latest reading is more than 4 days old, the "Latest day
  read" row turns orange and reads "No new reading since …". The values
  stopping while the connection said "Connected" looked like a bug of the
  integration, when Gaz de Bordeaux had published no new day.
- The log line of each refresh also gives how many days the website sent,
  with a value or not, and from which day: a support thread tells empty days
  from missing ones.
- Docs: what to do when the values no longer change.

## [1.1.0] - 2026-10-25

### Added

- Store catalog: search keywords (Gazpar, Linky, Régaz, NovaFixe, NovaFlex, heures creuses…)
  and the country (France), so the integration is easier to find and is listed for French
  installations.

### Changed

- Gladys 5.3.0 or later is now required (keywords and countries in the store catalog).
- Gladys integration SDK 0.16.

## [1.0.12] - 2026-10-23

- Maintenance release, no functional change.

## [1.0.11] - 2026-10-21

### Fixed

- Electricity on a Peak/Off-peak contract (Ecodigo and others): the daily
  consumption and cost were read as 0, so the widget, the month total and the
  chart stayed at 0 while the year total was right. The days are now read from
  their peak and off-peak values, as the Gaz de Bordeaux website does. The
  widget, the month total and the Energy module are correct at the next
  refresh; the days already published at 0 in the device history stay as they
  are.

### Changed

- The logs show, for each contract read, how many days came back, the latest
  one and the names of its fields (never their values), to help support.

## [1.0.10] - 2026-10-15

### Fixed

- "My contract prices" button: the prices are written with a decimal point in
  every language (0.160164 €/kWh, 15.87 €/month), as the number fields of the
  Gladys contract wizard take them. A "15,87" pasted there could become 1587: a
  subscription of about 51 € a day on the energy chart. If your chart shows
  that, correct the subscription in your contract.

## [1.0.9] - 2026-10-15

### Changed

- "My contract" energy contract templates: the prices are typed in the
  contract again ("kWh price", subscription), as with the other templates, so
  they show in the contract settings and in its JSON. Two templates: Base and
  Peak/Off-peak. The "My contract prices" button gives the values to type; a
  price change means a new contract ("Contract prices changed" scene
  trigger). A contract created with the previous version reads a price
  calendar that is no longer fed: create a new one.

### Removed

- The daily price calendar of the "My contract" template.

## [1.0.8] - 2026-10-15

### Changed

- "My contract" energy contract template: the one computed by Gladys, now
  named "Gaz de Bordeaux – My contract (customer account prices)". The kWh
  price is no longer typed (no fallback price): it comes every day from the
  price calendar the integration feeds. Only the subscription is typed.

### Removed

- The "My contract" template priced by the integration (delegated). Its
  contracts get no new cost: create a contract with the "My contract"
  template above, from the day after the end of the old one.

## [1.0.7] - 2026-10-15

### Added

- Energy contract template "Gaz de Bordeaux – My contract (computed by
  Gladys)": the kWh price of the customer account is published every day in a
  price calendar and Gladys computes the cost itself, with a real tariff. The
  subscription and a fallback kWh price are typed in the contract.
- "My contract prices" button: the prices of an electricity contract are also
  given as a Gladys tariff (JSON: kWh price, subscription, off-peak hours on
  Peak/Off-peak), ready to paste into a contract. A "My contract" contract has
  no tariff in Gladys, the integration prices it.

## [1.0.6] - 2026-10-15

- Maintenance release, no functional change.

## [1.0.5] - 2026-10-15

### Changed

- "My contract" energy contract template: nothing to type any more. The
  integration now also gives Gladys the subscription read on espaceclient
  (spread over the month like Gladys does), so the wizard asks for no price.
  A contract created with the first version keeps its typed subscription,
  counted once.

## [1.0.4] - 2026-10-15

### Added

- Energy contract template "Gaz de Bordeaux – My contract (customer account
  prices)" (Gladys 5.2+): pick it in the Gladys contract wizard and type only
  the subscription; the integration gives Gladys the kWh price of your own
  contract, read on espaceclient.gazdebordeaux.fr (Base or Peak/Off-peak, any
  offer). A price change applies from the day it is read, with no new
  contract to create. "My contract prices" now points to it.

## [1.0.3] - 2026-10-15

### Added

- "Contract prices changed" scene trigger: the current prices of
  espaceclient.gazdebordeaux.fr are read at every refresh, and a change (kWh,
  peak/off-peak or subscription) fires it once, with the new and previous
  values, to send yourself a message.
- The widget shows the current price of the contract, read on espaceclient.

## [1.0.2] - 2026-10-15

### Changed

- "My contract prices" now reads the current prices of your contracts on
  espaceclient.gazdebordeaux.fr (same email and password), as the line
  "Votre prix actuel" gives them, instead of computing them from the daily
  amounts (0.16066 €/kWh and 16.01 €/month instead of 0.160164 and 15.87 on
  a real account). When espaceclient cannot be read, it says where to find
  them.

### Removed

- The "Price paid" row of the widget, and the price change found in the
  readings: both were computed, so approximate.

### Fixed

- The Release workflow put the version heading inside the changelog intro.

## [1.0.1] - 2026-10-15

### Added

- First version of the Gaz de Bordeaux integration, built on the official
  JavaScript template: sign-in to the customer account (life.gazdebordeaux.fr),
  one device per contract (gas, electricity).
- Daily consumption, cost and gas volume, dated by day, with the last days
  imported when a device is created; month and year totals.
- Electricity contracts feed their daily consumption to the Gladys energy
  feature (`publishEnergyConsumption`).
- Cloud transport badge, flagged degraded when the latest reading is more than
  four days old.
- Scene triggers: new daily reading, high daily consumption (thresholds in the
  configuration), customer account unreachable.
- Scene actions: refresh the readings, get a consumption (last day, month,
  year).
- Dashboard widget: last day, month and year consumption and costs, a chart
  of the last 30 days and a Refresh button.
- Energy contract templates for the Gladys contract wizard (Gladys 5.2+):
  NovaFixe Élec, NovaFixe Bonus Élec and NovaFlex Élec, Base and
  Peak/Off-peak, with the official Gaz de Bordeaux prices of 1 October 2026
  as defaults.
- "My contract prices" button and a "Price paid" widget row: the kWh price,
  subscription, power and off-peak hours of your own contract, incl. VAT,
  computed from the customer account (a fixed price keeps its
  subscription-date price) within a cent of the daily amounts' rounding.
  Offers without a template (Ecodigo Elec, older offers): the docs say how
  to set their contract.
  A price change found in the readings is given with its day, the prices
  computed over the days since then, and what to do in Gladys (end the
  contract the day before, create a new one); the docs explain it.
- Monthly "Electricity prices" workflow: downloads the official price grids
  and opens a pull request when a price changes.
- "Test the connection" and "Refresh now" buttons in the configuration screen.
- English, French, German and Spanish texts and documentation.
- CI (format, lint, tests on Node 22 and 24, store checks, Docker build),
  Release, multi-arch build and GitHub Release workflows, Dependabot.
- `SECURITY.md` and `CLAUDE.md`.

[Unreleased]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.1.9...HEAD
[1.1.9]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.1.8...v1.1.9
[1.1.8]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.1.7...v1.1.8
[1.1.7]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.1.6...v1.1.7
[1.1.6]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.0.12...v1.1.0
[1.0.12]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.0.11...v1.0.12
[1.0.11]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.0.10...v1.0.11
[1.0.10]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.0.9...v1.0.10
[1.0.9]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.0.8...v1.0.9
[1.0.8]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.0.7...v1.0.8
[1.0.7]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/prohand/gladys-gazdebordeaux/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/prohand/gladys-gazdebordeaux/releases/tag/v1.0.1
