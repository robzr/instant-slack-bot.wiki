### Requirements

InstantSlackBot has been written using the stock OS X El-Capitan Ruby 2.0.0

Gem dependencies:
```bash
sudo gem install slack-ruby websocket-driver
```

### Running a basic bot

Obtain a Slack API token either by [registering a bot with your Slack team](https://my.slack.com/services/new/bot), or by [obtaining a developer test token](https://api.slack.com/docs/oauth-test-tokens) which is associated with your personal username.

Before running any of the example scripts, you'll need to set an environment variable with the token:
```bash
export SLACK_TOKEN='xoxb-24719318513-lWRQoiXByWkIDXJ7cLeXXXX'
```