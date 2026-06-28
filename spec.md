# Budget Bot - v1 Spec

A Telegram bot that takes a bank-app screenshot, extracts the transactions with an
LLM, lets you confirm or correct them in chat, and appends the confirmed rows to a
Google Sheet.

## Goal and scope

Prove that the screenshot-to-sheet loop is low-effort enough to actually keep using.
You send a screenshot every few days, fix anything off in chat, and the data stays in
sync without manual entry.

This is deliberately the smallest useful version. Keep using the existing budget sheet.
Don't build the full bank-recognition product or the web UI yet. If this loop feels
good, it's worth building properly. If it's annoying, almost nothing was spent finding
out.

**In scope:** photo in, extract, confirm/correct in chat, save to sheet.
**Not in scope yet:** dedup across overlapping screenshots, merchant to category memory,
per-transaction FX snapshots, multi-user, the TanStack web UI. These are parked in
"Later" below so the ideas aren't lost.

## Stack

- **Input:** Telegram (bot webhook).
- **Backend:** one Cloudflare Worker with Hono. The whole bot is essentially one POST
  route, stays on one platform and one language, and the future UI drops onto Pages
  right next to it. Comfortably free tier at this volume.
- **Vision / LLM:** OpenRouter via `fetch`.
- **Draft state:** Cloudflare KV, keyed by chat id, short TTL.
- **Storage:** Google Sheets, written through a small Apps Script web app (skips Google
  auth from the Worker entirely).

## Core flow

```
photo -> extract -> show rows -> (correct -> re-show)* -> confirm -> save
```

1. User sends a screenshot.
2. Worker acks Telegram immediately (200), does the real work in `waitUntil`.
3. Vision call extracts rows to JSON.
4. Bot replies with the parsed rows plus Confirm / Cancel buttons.
5. If the user types a correction, run the correction call and re-show.
6. On Confirm, POST the rows to Apps Script, which appends them to the sheet.
7. Delete the draft from KV.

## Key decisions

**Two LLM calls, not one.**
- Call 1, extract: image -> JSON array of rows.
- Call 2, correct: only runs if the user flags something. Feed it the prior JSON, the
  user's note, **and re-send the image**. Returns the full corrected array, not a diff.

Re-sending the image is the deliberate choice. Text-only correction can handle "that's
groceries, not eating out" but cannot recover "you missed the last row." Only the image
can. Re-sending costs little (still have the `file_id`) and makes corrections robust.

**Save is not an LLM call.** Confirm just fires the Apps Script POST. So the per-screenshot
cost is one vision call plus the occasional correction. Cheap.

**State lives in KV, not Durable Objects.** The photo and the "yes, save" are two separate
Telegram messages, so the pending JSON has to survive between them.
- Store the draft in KV keyed by chat id, short TTL so abandoned drafts self-clean.
- Put a small draft-id in the buttons' `callback_data` (64-byte limit, full JSON won't
  fit).
- Rule: if a pending draft exists for that chat, treat any typed text as a correction.

**Ack fast or get duplicates.** Telegram retries if the webhook is slow, which would
double-write rows. Return 200 right away, then extract + write in the background via
`c.executionCtx.waitUntil`. This is the main Workers-specific gotcha.

**Guard double-taps.** Delete the draft on successful save so a second tap can't
double-write.

**Write straight to Transactions, no Inbox tab.** The confirm step in chat is already the
review gate, so a bad read can't reach the sheet unconfirmed. The Inbox tab would be
redundant ceremony.

## Photo flow (Telegram -> OpenRouter)

Telegram gives a `file_id`, not the bytes. Steps:

1. `getFile` with the `file_id` to get a file path.
2. Download the bytes from Telegram's file endpoint.
3. base64 the bytes.
4. Send to OpenRouter as an image content block.

Workers does all of this natively with `fetch` and `arrayBuffer`. Screenshots are small,
so memory is a non-issue.

## Data model

Rows match the existing sheet's Transactions tab:

| Field    | Notes                                              |
|----------|----------------------------------------------------|
| date     | resolve relative dates against the received date   |
| category | model guesses against the known category list      |
| note     | merchant or short description                       |
| amount   | KRW for v1                                          |

The extraction prompt must include the category list so the model guesses real
categories instead of inventing them. One screenshot is usually a list, so one image
becomes several rows.

Currency: v1 assumes KRW (Korean bank app). The multi-currency split (RUB income, FX
rate) stays in the sheet, not the bot, for now.

## Apps Script sheet-writer

A script bound to the budget sheet, deployed as Deploy -> Web app. Gives a URL that the
Worker POSTs to. Because the script already runs inside the Google account, it writes to
the sheet with zero auth setup.

```javascript
function doPost(e) {
  const secret = e.parameter.secret;
  if (secret !== 'your-shared-secret') {
    return ContentService.createTextOutput('nope');
  }

  const data = JSON.parse(e.postData.contents); // { rows: [...] }
  const sheet = SpreadsheetApp
    .getActiveSpreadsheet()
    .getSheetByName('Transactions');

  data.rows.forEach(r => {
    sheet.appendRow([r.date, r.category, r.note, r.amount]);
  });

  return ContentService.createTextOutput('ok');
}
```

The Worker fires one HTTP request at this URL with the confirmed rows and a shared
secret.

**Tradeoffs to accept:** the secret-in-URL is weak security, fine for a personal bot
writing budget rows. Apps Script quotas (execution time, calls per day) are generous and
a once-every-few-days bot won't approach them. Redeploys can mint a new version, so
manage the deployment a bit when the script changes.

## Cost shape

Per screenshot: 1 vision call, sometimes a 2nd correction call. Save is free. Hosting is
free tier (Workers, KV, Pages). OpenRouter usage is the only real cost and it's small.

## Later (parked, not v1)

Good ideas from the discussion that don't belong in the first build:

- **Dedup** across overlapping screenshots via a synthetic key (date, amount, merchant),
  for when sends overlap and repeat rows.
- **Merchant to category memory:** tag a merchant once, store the mapping, auto-categorize
  after that. This is what makes it low-effort long term.
- **Per-transaction FX snapshot:** store original amount, currency, and the rate at entry
  time instead of one mutable rate, so past months don't shift when RUB moves. A daily
  cron Worker can pull the rate into storage.
- **Partition by Telegram user id** from the start if family use ever matters.
- **Web UI:** TanStack (Table for the review grid, Query for data, Router for viz routes)
  on React + Vite, deployed to Pages next to the bot. Possibly a Telegram Mini App so
  auth comes free from Telegram's signed init data.
- **Storage upgrade:** move off Sheets to D1 when the bot outgrows it, with a proper
  service account or D1 instead of Apps Script.

## Open question carried forward

None blocking. The image-resend correction approach is the decided default. First build
target is the core loop end to end against the existing sheet.
