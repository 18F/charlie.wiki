# Charlie developer documentation

## Internal APIs

### Injected into Bolt

- [[Brain]] - persistent key/value store
  - [`initialize(...)`](Brain#initializeobject-config--promise)
  - [`get(...)`](Brain#getstring-key--json-serializable)
  - [`set(...)`](Brain#setstring-key-json-serializable-value--promise)

### Utilities

- [[Cache]] - cache the results of intensive operations
  - [`cache(...)`](Cache#cachestring-key-number-lifetime-function-callback)
- [[Dates]] - date helpers
  - [`getNextHoliday(...)`](Dates#getnextholidaystring-timesone--object)
- [[Help messages|HelpMessages]] - publish messages to Charlie's help responder
  - [`getHelp()`](HelpMessages#gethelp)
  - [`registerInteractive(...)`](HelpMessages#registerinteractivestring-name-string-trigger-string-helptext-bool-directmention)
  - [`registerNonInteractive(...)`](HelpMessages#registernoninteractivestring-name-string-helptext)
  - [`type`](HelpMessages#type)
- [[Holidays]] - holiday helpers
  - [`emojis`](Holidays#emojis)
- [[Home page|HomePage]] - publish information to Charlie's home page
  - `getDidYouKnow(...)`
  - `getInteractive(...)`
  - `refresh(...)`
  - `registerDidYouKnow(...)`
  - `registerInteractive(...)`
  - `registerRefresh(...)`
- [[Opt-out|OptOut]] - allow users to opt out of Charlie responses
  - [`optOut(...)`](OptOut#function-optoutstring-key-string-name-string-description--object)
  - [`optOutOptions`](OptOut#property-optoutoptions)
- [[Slack]] - interact with the Slack API more directly
  - `addEmojiReaction(...)`
  - `getChannelID(...)`
  - `getSlackUsers(...)`
  - `getSlackUsersInConversation(...)`
  - `postEphemeralMessage(...)`
  - `postEphemeralResponse(...)`
  - `postMessage(...)`
  - `sendDirectMessage(...)`
  - `setClient(...)`
- [[Stats]] - store or retrieve statistics on Charlie's usage
  - `incrementStats(...)`
- [[Tock]] - interact with the Tock API
  - `getCurrent18FTockUsers(...)`
  - `get18FTockTruants(...)`
  - `get18FTockSlackUsers(...)`
