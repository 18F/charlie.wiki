# Charlie developer documentation

## Internal APIs

### Injected into Bolt

* [[Brain]] - persistent key/value store
   * [`initialize(...)`](Brain#initialize)
   * [`get(...)`](Brain#get)
   * [`set(...)`](Brain#set)

### Utilities

* [[Cache]]
  * `cache(...)`
* [[Dates]]
   * `getNextHoliday(...)`
* [[Help messages|HelpMessages]]
   * `getHelp()`
   * `registerInteractive(...)`
   * `registerNonInteractive(...)`
   * `type`
* [[Holidays]]
   * `emojis`
* [[Home page|HomePage]]
   * `getDidYouKnow(...)`
   * `getInteractive(...)`
   * `refresh(...)`
   * `registerDidYouKnow(...)`
   * `registerInteractive(...)`
   * `registerRefresh(...)`
* [[Opt-out|OptOut]]
   *  `optOut(...)`
* [[Slack]]
   * `addEmojiReaction(...)`
   * `getChannelID(...)`
   * `getSlackUsers(...)`
   * `getSlackUsersInConversation(...)`
   * `postEphemeralMessage(...)`
   * `postEphemeralResponse(...)`
   * `postMessage(...)`
   * `sendDirectMessage(...)`
   * `setClient(...)`
* [[Stats]]
   * `incrementStats(...)`
* [[Tock]]
   * `getCurrent18FTockUsers(...)`
   * `get18FTockTruants(...)`
   * `get18FTockSlackUsers(...)`
