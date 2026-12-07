<p align="center">
  <img src="docs/images/banner.svg" alt="supermealplanner-ios: tonight's plate, read off the counter." width="100%">
</p>

# SuperMealPlanner for iPhone

The phone app for [SuperMealPlanner](https://github.com/GeiserX/SuperMealPlanner), a self-hosted
household meal planner. It shows today's plates, the week, the shopping list and the batch-cooking
sheet from **your own server** — there is no service behind this app and no account to create.

It is a client, the way a Jellyfin or a Home Assistant app is: you type the address of the
SuperMealPlanner your household already runs, pair the phone once, and that is it.

<!-- screenshots go here once the first TestFlight build is out -->

## How pairing works

There is no password to type or to lose.

1. Send `/pair` (`/vincular` in Spanish) to your household's Telegram bot, in a **private** chat.
2. It answers with six digits, good for ten minutes and for one phone.
3. Type them into the app with the server's address.

The app gets a long-lived token and keeps it in the phone's keychain. Nothing else on the phone can
read it, it is never written to the cache the widget reads, and it never leaves the device except as
an `Authorization` header to your own server.

To take a phone away — lost, sold, or an ex-flatmate — use `/devices` in the bot or **Me → Paired
phones** in the app. The next call that phone makes gets a 401 and the app returns to the pairing
screen by itself.

No server yet? **Try the demo** on the pairing screen opens the whole app on an invented household,
answered from inside the app. Ticks, votes and log entries work until you tap **Leave demo**.

## What it shows

| Screen | |
|---|---|
| **Today** | Every meal in the order it is eaten, with each person's plate: the ingredient lines already scaled, the calories and the protein. 👍/👎 on a dish feeds the next draw. |
| **Week** | Seven days of dish names, today marked. |
| **Shopping** | The week's list per store, in aisle order, with the ticks shared live with the laptop and with everyone else's phone. Swipe for «I have it at home». Below it, the pantry: what is at home and when fresh food goes off. |
| **Kitchen** | The week's jobs with their times — defrost, cook, shop — and a batch afternoon's sheet: every dish, how much, which container goes where. |
| **Me** | Weight, waist and the day's numbers, how the trend is going, the paired phones and the server. |
| **Widget** | What's for the next meal, on the home screen. |

The plan, the portions and the rules are the server's: the app never recomputes any of them, so what
it shows is what the web page shows.

## Requirements

- iPhone on iOS 17 or newer.
- A SuperMealPlanner server **0.16.0 or newer**, reachable from the phone, with its Telegram bot
  running. Older versions have no `/api/v1`.

The server's own notes on exposing the API — and only the API — to the internet are in
[docs/api.md](https://github.com/GeiserX/SuperMealPlanner/blob/main/docs/api.md).

## Building it

`project.yml` is the single source of truth: targets, settings, version and build number. The
`.xcodeproj` is generated and never committed.

```bash
brew install xcodegen
xcodegen generate
xcodebuild test -project SuperMealPlanner.xcodeproj -scheme SuperMealPlanner \
  -destination "platform=iOS Simulator,id=$(scripts/pick-simulator.sh)" -parallel-testing-enabled NO
```

CI runs the same on every pull request, then builds the Release configuration unsigned.
A merge to main that bumps `MARKETING_VERSION` is a release: once CI is green on that commit,
`release.yml` archives it, uploads it to TestFlight with the commit count as the build number, and
tags it `vX.Y.Z`. A `vX.Y.Z` tag pushed by hand releases too. It needs these repository secrets:

| Secret | |
|---|---|
| `APPSTORE_ISSUER_ID`, `APPSTORE_KEY_ID`, `APPSTORE_PRIVATE_KEY` | App Store Connect API key for the upload |
| `DIST_CERTIFICATE_P12`, `DIST_CERTIFICATE_PASSWORD` | Apple Distribution certificate, base64 |
| `PROFILE_APP`, `PROFILE_WIDGET` | App Store provisioning profiles, base64 |

## Layout

```
Shared/           compiled into the app, the widget and the tests
  Models.swift    the shapes /api/v1 answers with
  Client.swift    the only place that talks to a server
  Account.swift   the keychain item, the remembered server, address parsing
  Cache.swift     the last good answer per screen, in the app group
  Demo.swift      the invented household "Try the demo" answers from
SuperMealPlanner/ the app: AppModel plus one view per screen
SuperMealPlannerWidget/  the home screen widget, which reads the cache and never the network
SuperMealPlannerTests/   the client against a stubbed server, the shapes, the cache
SuperMealPlannerUITests/ one test that pairs against a real server, for the check before a release
```

The UI test is skipped unless it is handed a server and a code, which keeps both out of the
repository and out of CI:

```bash
echo '{"server":"comidas.example.com","code":"418203"}' > /tmp/smp-ui.json
xcodebuild test -project SuperMealPlanner.xcodeproj -scheme SuperMealPlanner \
  -destination "platform=iOS Simulator,id=$(scripts/pick-simulator.sh)" \
  -only-testing SuperMealPlannerUITests -resultBundlePath build/ui.xcresult
```

It walks every tab and attaches a screenshot of each, which is where the App Store screenshots come
from.

## Useful tools & discounts

This app needs a SuperMealPlanner server the phone can reach. If you do not have a machine for it yet, these can host it:

- **[Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB)** — a VPS to run the SuperMealPlanner server this app talks to; **up to 20% off** your first 12+ month plan (new customers, code `ZETQINFOOMAB`).
- **[Railway](https://railway.com?referralCode=QfZlHJ)** — hosts the server for you, with a volume for its data folder; **$20 credit** when you sign up through this link as a new Railway user and upgrade to a paid plan.
- **[CashPilot](https://github.com/GeiserX/CashPilot)** — another project by the same author: a self-hosted dashboard that puts idle homelab hardware to work.
- More tools and discounts across GeiserX projects: **[geiserx.github.io/referrals](https://geiserx.github.io/referrals/)**.

<sub>Some links above may be affiliate links — if you use them, the author may earn a small commission at no extra cost to you, which helps keep this project maintained. Direct support: [GitHub Sponsors](https://github.com/sponsors/geiserx) · [Buy Me a Coffee](https://www.buymeacoffee.com/geiser).</sub>

## Licence

MPL-2.0. See [LICENSE](LICENSE). The server is AGPL-3.0-or-later; this app is a separate
program that talks to it over HTTP.
