# Charlie developer documentation

## Internal APIs

### Injected into Bolt

- [[Brain]] - persistent key/value store
  - [`initialize(...)`](Brain#initializeobject-config--promise)
  - [`get(...)`](Brain#getstring-key--json-serializable)
  - [`set(...)`](Brain#setstring-key-json-serializable-value--promise)

### Utilities

- [[Cache]]
  - [`cache(...)`](Cache#cachestring-key-number-lifetime-function-callback)
- [[Dates]]
  - [`getNextHoliday(...)`](Dates#getnextholidaystring-timesone--object)
- [[Help messages|HelpMessages]]
  - `getHelp()`
  - `registerInteractive(...)`
  - `registerNonInteractive(...)`
  - `type`
- [[Holidays]]
  - [`emojis`](Holidays#emojis)
- [[Home page|HomePage]]
  - `getDidYouKnow(...)`
  - `getInteractive(...)`
  - `refresh(...)`
  - `registerDidYouKnow(...)`
  - `registerInteractive(...)`
  - `registerRefresh(...)`
- [[Opt-out|OptOut]]
  - `optOut(...)`
- [[Slack]]
  - `addEmojiReaction(...)`
  - `getChannelID(...)`
  - `getSlackUsers(...)`
  - `getSlackUsersInConversation(...)`
  - `postEphemeralMessage(...)`
  - `postEphemeralResponse(...)`
  - `postMessage(...)`
  - `sendDirectMessage(...)`
  - `setClient(...)`
- [[Stats]]
  - `incrementStats(...)`
- [[Tock]]
  - `getCurrent18FTockUsers(...)`
  - `get18FTockTruants(...)`
  - `get18FTockSlackUsers(...)`
