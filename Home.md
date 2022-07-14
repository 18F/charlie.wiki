# Charlie developer documentation

## Internal APIs

### Injected into Bolt

* [[Brain]]
   * [`initialize(...)`](Brain#initialize)
   * [`get(...)`](Brain#get)
   * [`set(...)`](Brain#set)

### Utilities

* [[Cache]]
  * `cache(...)`
* [[Dates]]
   * `getNextHoliday(...)`
* [[HelpMessages|Help messages]]
   * `getHelp()`
   * `registerInteractive(...)`
   * `registerNonInteractive(...)`
   * `type`
* [[Holidays]]
   * `emojis`
* [[HomePage|Home page]]
   * `getDidYouKnow(...)`
   * `getInteractive(...)`
   * `refresh(...)`
   * `registerDidYouKnow(...)`
   * `registerInteractive(...)`
   * `registerRefresh(...)`
* [[OptOut|Opt-out]]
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
