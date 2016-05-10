### Requirements

InstantSlackBot runs on Ruby 2.0.0 with minimal gem dependencies.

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

This example uses a String class condition and action.  Whenever the text 'hi' shows up in a message in a channel that the Bot is monitoring, it responds with 'Hello!'.  String based conditions and actions are not very flexible, but it's a starting point.

<img src="https://raw.githubusercontent.com/robzr/instant-slack-bot/master/examples/pics/one_line_slack.png" 
  alt="Example output from one line bot" width=252 height=98>

### Regexp Bot

Regular Expressions (Regexp Class) can be used for somewhat more flexible conditions.

```ruby
InstantSlackBot::Master.new(bots: { conditions: /^hi/, action: 'Hello!' }).run
```

### Blocks (Procs & Methods)

By passing Procs (Lambdas) or Methods for conditions and actions, we can start adding more sophisticated logic into both conditions and actions.  We can also return Hashes for custom message formatting or message sending parameters.

```ruby
condition = lambda { |message|
  message =~ /^happy\b/ && !Time.new.monday?
}
InstantSlackBot::Master.new(
  bots: { 
    conditions: condition, 
    action: { text: 'Hello!', use_api: :rtm }
  }
).run
```

### Class Inheritance

For the most flexibility, inherit the InstantSlackBot::Bot class and override the conditions & action methods.

```ruby
Class Bob << InstantSlackBot::MyBot
  def conditions(message)
    message =~ /^happy\b/ && !Time.new.monday?
  end  
 
  def action(message) 
    { text: 'Happy not-Monday, #{message['username']}.' }
  end
end

master = InstantSlackBot::Master.new
master << Bob.new
master.run
```

### Other Examples

[See complete examples.](https://github.com/robzr/instant-slack-bot/tree/master/examples).

<img src="https://raw.githubusercontent.com/robzr/instant-slack-bot/master/examples/pics/weather_bot_slack.png"
  alt="Example output from WeatherBot" width=840>