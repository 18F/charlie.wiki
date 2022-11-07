# Charlie developer documentation > Internal APIs

## Injected into Bolt

- [[Brain]] - persistent key/value store
  - [`initialize(...)`](Brain#function-initializeobject-config--promise)
  - [`get(...)`](Brain#function-getstring-key--json-serializable)
  - [`set(...)`](Brain#function-setstring-key-json-serializable-value--promise)

## Utilities

- [[Cache]] - cache the results of intensive operations
  - [`cache(...)`](Cache#function-cachestring-key-number-lifetime-function-callback)
- [[Dates]] - date helpers
  - [`getNextElectionDay(...)`](Dates#function-getnextelectionday--object)
  - [`getNextHoliday(...)`](Dates#function-getnextholidaystring-timesone--object)
- [[Help messages|HelpMessages]] - publish messages to Charlie's help responder
  - [`getHelp()`](HelpMessages#function-gethelp)
  - [`registerInteractive(...)`](HelpMessages#function-registerinteractivestring-name-string-trigger-string-helptext-bool-directmention)
  - [`registerNonInteractive(...)`](HelpMessages#function-registernoninteractivestring-name-string-helptext)
  - [`type`](HelpMessages#property-type)
- [[Holidays]] - holiday helpers
  - [`emojis`](Holidays#property-emojis)
- [[Home page|HomePage]] - publish information to Charlie's home page
  - [`getDidYouKnow(...)`](HomePage#getdidyouknowstring-userid--slackmessageblock)
  - [`getInteractive(...)`](HomePage#getinteractivestring-userid--slackmessageblock)
  - [`refresh(...)`](HomePage#refreshstring-userid-slackclient-client--promise)
  - [`registerDidYouKnow(...)`](HomePage#registerdidyouknowfunctionltslackmessageblock-callback)
  - [`registerInteractive(...)`](HomePage#registerinteractivefunctionltslackmessageblock-callback)
  - [`registerRefresh(...)`](HomePage#registerrefreshfunction-callback)
- [[Opt-out|OptOut]] - allow users to opt out of Charlie responses
  - [`optOut(...)`](OptOut#function-optoutstring-key-string-name-string-description--object)
  - [`optOutOptions`](OptOut#property-optoutoptions)
- [[Slack]] - interact with the Slack API more directly
  - [`addEmojiReaction(...)`](Slack#function-addemojireactionslackmessage-msg-string-reaction--promise)
  - [`getChannelID(...)`](Slack#function-getchannelidstring-channelname--slacktoken-string--options---promiseltstring)
  - [`getSlackUsers(...)`](Slack#function-getslackusers-slacktoken-string--options--promiseslackuser)
  - [`getSlackUsersInConversation(...)`](Slack#function-getslackusersinconversation-client-slackclient-event--channel-string--options--promiseslackuser)
  - [`postEphemeralMessage(...)`](Slack#function-postephemeralmessagemessage-msg--slacktoken-string--options--promise)
  - [`postEphemeralResponse(...)`](Slack#function-postephemeralresponseslackmessage-tomsg-message-msg--slacktoken-string--options--promise)
  - [`postMessage(...)`](Slack#function-postmessagemessage-message--slacktoken-string--options--promise)
  - [`sendDirectMessage(...)`](Slack#function-senddirectmessagestringstring-to-message-message--slacktoken-string--options--promise)
  - [`setClient(...)`](Slack#function-setclientslackclient-client)
- [[Stats]] - store or retrieve statistics on Charlie's usage
  - [`incrementStats(...)`](Stats#function-incrementstatsstring-name)
- [[Tock]] - interact with the Tock API
  - [`getCurrent18FTockUsers(...)`](Tock#function-getcurrent18ftockusers--promisetockuser)
  - [`get18FTockTruants(...)`](Tock#function-get18ftocktruantsmoment-now-number-weeksago--promisetockuser)
  - [`get18FTockSlackUsers(...)`](Tock#function-get18ftockslackusers--promisetockslackuser)
