###One-line Example

InstantSlackBot can be created and run in as little as one line:
```ruby
InstantSlackBot::Master.new(token: token, bots: { conditions: 'hi', action: 'Hello!' }).run
```
<img src="https://raw.githubusercontent.com/robzr/instant-slack-bot/master/examples/pics/one_line_slack.png" 
  alt="Example output from one line bot" width=252 height=98>

###Procs & Methods
By passing Procs or Methods for conditions and actions, more [sophisticated bots can easily be made](https://github.com/robzr/instant-slack-bot/tree/master/examples).

<img src="https://raw.githubusercontent.com/robzr/instant-slack-bot/master/examples/pics/weather_bot_slack.png"
  alt="Example output from WeatherBot" width=815 height=542>