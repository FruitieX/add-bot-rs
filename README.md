# add-bot-rs

Telegram bot for a group that plays Counter-Strike 2 together. It runs game
queues (`/add`, `/1930`), shows players' stats, form, rankings and match history
from [Leetify](https://leetify.com/), and answers a few household questions
(electricity price, weather).

## Running

1. Copy `Settings.toml.example` to `Settings.toml` in the working directory and
   fill in the Telegram bot token and the Telegram nickname → steamID64 mappings.
   `[weather]` enables `/weather` and `/temperature`; `[leetify]` holds an
   optional API key and match-detail cache path; `[electricity]` overrides the
   `/el` cost assumptions.
2. Run `cargo run --release -- --tz Europe/Helsinki`. `--tz` (default `UTC`) is
   the calendar used for timed queues, "today", and the 90-day charts.

Environment: `RUST_LOG` sets the log filter (default `warn`);
`ADD_BOT_LEETIFY_MATCH_CACHE_PATH` overrides the match cache path;
`ADD_BOT_COMMIT` sets the commit `/version` reports when building without Git.

Checks: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`,
`cargo test`. The container image is built and deployed by CI on pushes to
`main`.

## Commands

`/help` lists the commands; `/help all` gives every command with examples.
Commands with bad arguments reply with what was wrong and a valid example.
Stats and form default to yourself, charts to all configured players; add
`@username` to target one player.

| Command | What it does |
| --- | --- |
| `/add`, `/1930` | Join or leave the instant queue (expires after 30 minutes) or a queue at any HHMM time |
| `/ls`, `/rm` | List queues; leave all queues |
| `/predict [n]` | Predicted win rate for each queue's lineup from the latest n matches (default 30), weighted by lineup overlap |
| `/stats`, `/form` | Recent results and Leetify ratings; recent form as an emoji grid (see themes) |
| `/results` | Matches over the last 90 days: totals, rolling 20-match win rate and one square per match |
| `/activity [calendar]` | Games per day over the last 90 days, as bars (default) or a calendar heatmap |
| `/lastplayed`, `/hallofshame` | Last verified squad match; days since each player's last squad match |
| `/halloffame`, `/wingman`, `/<map>` | Premier, Wingman or map rank leaderboards |
| `/aim`, `/positioning`, `/utility`, `/opening`, `/clutch`, `/teamflash` | Leetify metric leaderboards |
| `/el` | Electricity spot price chart, with a cost estimate per queued match |
| `/weather`, `/temperature` | Current conditions and forecast for the configured location |
| `/version` | Package version and deployed commit |

Win percentages exclude ties throughout; ties still count as games played.
Squad and teammate figures only count matches where full rosters show the
players on the same team.

## Form themes

Pick icons with `/form halloween`, `/stats burger 5` or `/form @username panda`;
row width is 5 or 10. Choosing a theme for your own stats saves it as your
preference. Built-in themes: `squares` (default), `letters`, `trophy`, `drama`,
`mood`, `moon`, `xmas`, and:

| Theme | Win | Loss | Tie |
| --- | --- | --- | --- |
| `halloween` | 🎃 | 👻 | 🍬 |
| `burger` | 🍔 | 🥬 | 🍟 |
| `panda` | 🐼 | 🐻 | 🎋 |
| `noodle` | 🍜 | 🫗 | 🥢 |
| `pirate` | 💰 | ☠️ | ⚓ |
| `space` | 🚀 | ☄️ | 🛸 |
| `cat` | 😸 | 😿 | 😼 |
| `dog` | 🦴 | 💩 | 🐕 |
| `weather` | ☀️ | ⛈️ | ☁️ |
| `garden` | 🌻 | 🥀 | 🌱 |
| `arcade` | 👾 | 💥 | 🕹️ |
| `slop` | 🤖 | 🗑️ | 🫠 |
| `hotdog` | 🌭 | 💩 | 🥖 |
| `stocks` | 📈 | 📉 | ➖ |
| `team` | 🏆 | 🚑 | 🤝 |
| `random` | Random | Random | Random |
| `counterstrike` / `cs2` / `kynäri` | 💣 | 🐔 | 🛡️ |
| `mistakes` | 🎯 | 🤦 | 🤷 |
| `bike` | 🚴 | 💥 | 🚲 |
| `car` | 🏎️ | 🚧 | 🚗 |
| `traffic` | 🟢 | 🔴 | 🟡 |

`random` picks a win, loss and tie emoji from three separate pools of 60 on
every request. A custom theme is three emoji in win/loss/tie order, e.g.
`/form 🍟🥬➖` or `/stats @username 🍟 🥬 ➖ 10`; it is saved like a named theme.

## Electricity estimate

When the chat has active queues, `/el` adds the estimated electricity cost of one
match per PC:

```text
energy (kWh) = PC power (kW) × estimated match duration (hours)
cost = time-weighted Porssisahko spot price × energy + transfer charge × energy
```

- Instant queues are priced as if starting now, timed queues from their next
  occurrence.
- Match duration is 2 minutes per round, averaged over the newest 30 completed
  Leetify matches (Leetify does not report durations).
- Defaults: a 500 W PC and Caruna Espoo Yleissiirto's variable transfer charge of
  2.77 c/kWh including VAT (tariff from 2026-01-01); override both in
  `[electricity]`. Porssisahko prices include VAT. The fixed monthly transfer fee
  and electricity tax are not included.

Sources: [Porssisahko](https://porssisahko.net/),
[Caruna Espoo network tariff](https://caruna.fi/tuotteet-ja-palvelut/kotiin-ja-kiinteistoon/verkkopalveluhinnastot/verkkopalveluhinnasto-caruna-0).

## State and delivery

All queue and preference state is in `state.json` in the working directory. Run
one bot process with a writable directory (the homelab deployment is a single
replica with the `Recreate` strategy).

- Writes go to a temporary file that is synced and renamed over `state.json`.
  A failed save before the rename rolls the change back; a failure after it is
  reported as saved but not confirmed durable.
- A missing file starts empty. An unreadable or malformed file, or one from a
  newer schema version, stops startup and is left untouched: repair or restore
  it before restarting. Older files are migrated in place.
- Queues store absolute UTC deadlines and their forum topic. After a restart,
  overdue queues are processed; more than five minutes late, they are announced
  as expired rather than as time to play.
- Notifications are saved with the change that causes them and retried with
  capped backoff, respecting Telegram's rate limits. Permanent failures stay in
  `pending_notifications` with `blocked = true` and the reason in
  `last_failure`. To retry one after fixing the cause, stop the bot, set
  `blocked` to false and `next_attempt` to a past time, then restart; delete the
  entry to drop it. Telegram has no idempotency key, so a crash between sending
  and saving the receipt can still produce a duplicate.
