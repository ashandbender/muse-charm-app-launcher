# Muse Charm App Launcher

A launcher for the Muse Charm (480×480): Ash's Charm apps as marbles that
roll around the screen as you tilt the Charm — tap one to open it. Each app
is a separate Muse Space, linked from the launcher with a simple relative
href (`../<slug>/`), so the marbles resolve when the launcher sits alongside
the other Spaces.

> **Designed for Muse — especially for use on the Muse Charm — by
> [@ashandbender](https://github.com/ashandbender) and Bender, his Muse.**

![Ash and Bender](assets/ash-and-bender-avatar.jpg)

## Credit

The launcher pattern — tilt-rolling marble icons, the framed field with the
camera teardrop dip, the Start Sensors gate, and sibling Spaces linked with
relative hrefs — comes from **jdtimothy's
[muse-charm-game-launcher](https://github.com/jdtimothy/muse-charm-game-launcher)**
(MIT). This launcher adapts that pattern for Ash's own apps instead of the
example games. Thanks, jdtimothy!

## The apps

- **Macro Tracker** (`../muscle-plan-tracker/`) — calories and protein
  against daily targets, weight trend, next meal time.
  Repo: [macro-tracker](https://github.com/ashandbender/macro-tracker)
- **Stock Tracker** (`../stock-tracker/`) — AAPL, MSFT, NVDA, META, VTI and
  SPY prices with intraday charts.
  Repo: [stock-tracker](https://github.com/ashandbender/stock-tracker)
- **PATH Trains** (`../grove-street-path/`) — next PATH departures from the
  nearest station (Grove Street by default).
  Repo: [muse-charm-path-app](https://github.com/ashandbender/muse-charm-path-app)
- **Calm Down** (`../calm-down/`) — tap when overwhelmed for a calming
  statement and a slow breathing guide.
  Repo: [calm-down](https://github.com/ashandbender/calm-down)
- **Magic 8-Ball** (`../magic-8-ball/`) — shake the Charm for a dumb,
  sarcastic answer.
  Repo: [magic-8-ball](https://github.com/ashandbender/magic-8-ball)
- **Meeting Phrases** (`../meeting-phrase-generator/`) — tap for a
  meaningless but impressive-sounding corporate phrase.
  Repo: [meeting-phrase-generator](https://github.com/ashandbender/meeting-phrase-generator)

## How it works

One self-contained `index.html`, no build step. Tilt comes from the
Accelerometer + Gyroscope (Generic Sensor API) through a complementary
filter; the marbles roll with springy collisions and a weak haptic tick on
impacts. The Charm delivers no sensor readings until the first touch, so a
**Start Sensors — tap to wake** button gates the tilt. Without sensors
(desktop preview) the marbles drift gently and can be dragged; a clean tap
still follows the link.

## License

MIT — see `LICENSE`. The original launcher pattern is MIT-licensed by
jdtimothy; see the credit above.
