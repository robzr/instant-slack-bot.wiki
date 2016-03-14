### Project Goals
- Learning exercise for Ruby and implementing Ruby conventions
- Make creating a bot as simple as possible
- Do as much repetitive work behind the scenes as possible
- Leave as much of the native Slack API accessible as possible
- Maintain consistency with established Ruby API convention
- Emphasis on performance with (tunable) multithreaded approach

### How does it work?
* Create a **InstantSlackBot::Master** instance to communicate with the Slack API - 
[get an API token here](https://api.slack.com/docs/oauth-test-tokens).
* Create at least one **InstantSlackBot::Bot**. Each Bot needs at least one condition and an action.
* **conditions** determine when the Bot responds and can be as simple as a text string or 
  regular expression which is matched against each message, or Procs/Methods for more sophisticated logic.
* Multiple conditions can matched with boolean **and** or **or** logic (**or** is the default).
* An **action** forms the response when the conditions are met. An action can be as simple as a text string, but 
will usually be a Proc/Lambda or Method.
* When using Procs/Lambdas or Methods for conditions or actions, a hash argument will pass the received message & more
* Full access to the Slack API is available to both actions and conditions
* For the most flexibility, inherit the Bot class and override the #conditions and #action methods (see [class-example](https://github.com/robzr/instant-slack-bot/blob/master/examples/class-bot)).
* Finally, register the Bots with the Master and call **Master#run** to begin operation.

####[TODO](TODO)

####[License & Credits](License-&-Credits)