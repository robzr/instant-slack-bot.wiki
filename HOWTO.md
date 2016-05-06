### Requirements

InstantSlackBot has been written using the stock OS X El-Capitan Ruby 2.0.0

Gem dependencies:
```bash
sudo gem install slack-ruby websocket-driver
```

### Before running a bot

Obtain a Slack API token either by [registering a bot with your Slack team](https://my.slack.com/services/new/bot), or by [obtaining a developer test token](https://api.slack.com/docs/oauth-test-tokens) which is associated with your personal username.

Before running any of the example scripts, you'll need to set an environment variable with the token:
```bash
export SLACK_TOKEN='xoxb-24719318513-lWRQoiXByWkIDXJ7cLeXXXX'
```

### One-liner Bot

InstantSlackBot can be created and run in as little as one line:
```ruby
InstantSlackBot::Master.new(bots: { conditions: 'hi', action: 'Hello!' }).run
```

This example uses a String class condition and action.  Whenever the text 'hi' shows up in a message in a channel that the Bot is monitoring, it responds with 'Hello!'.  In practice, String based conditions and actions are not very practical, but it's a nice starting point.

<img src="https://raw.githubusercontent.com/robzr/instant-slack-bot/master/examples/pics/one_line_slack.png" 
  alt="Example output from one line bot" width=252 height=98>

### Regex Bot

By passing Procs/Lambdas or Methods for conditions and actions, or by extending the InstantSlackBot::Bot class, more [sophisticated bots can easily be made](https://github.com/robzr/instant-slack-bot/tree/master/examples).
