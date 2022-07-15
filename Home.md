# Charlie developer documentation

Charlie is built using Slack's [Bolt](https://slack.dev/bolt-js/) SDK for
Node.js. The app starts by configuring a Bolt "App," attaching a [[brain]] to
it for ease-of-use, starting its web listener, and then starting up all of the
individual bots defined in the `src/scripts` directory.

> **Nomenclature**
>
> - This wiki uses the term "bot" to refer to the modules that provide
>   user-facing functionality to Charlie. So, for example, "QEX Expander" is a
>   bot.
> - This wiki uses the term "script" to refer to modules in the `src/scripts`
>   directory that engage with the Bolt API but do not necessarily provide
>   user-facing functionality, such as `home`, which handles rendering
>   information provided by bots, but does not create any information itself.
> - This wiki uses the term "utility" to refer to modules in the `src/utils`
>   directory that provide functionality meant to be consumed by scripts or
>   bots.

## Development environment

## Creating Bots

Charlie is mostly a collection of bots. Creating a bot is not particularly
difficult, though making it interesting might be. For more information about
how Charlie initializes and loads bots, see the [[Creating bots|CreatingBots]]
documentation.

## Internal APIs

Charlie has a bunch of utilities to help make bots and scripts easier to author.
See the [[Internal APIs|InternalAPIs]] documentation for more information.
