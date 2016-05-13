** Redo structure
- Rename Master to ? Something better
- Create shared message bus/queue for classes (plugins)
- Make plugins appear to be options on master

**Make inheritence of Master#options consistent for all Bot#options (ex: :use_api)**
- This is largely done, and use of options that overlap native Slack API functions is largely removed

**Standardize/simply access to Slack API for Bots**
Finished but need to document.
- Bot#master= registers the master with the bot (TBD: unregister when removing a bot from a master)
- Bot#slack is a shortcut to master.slack, which allows for direct interaction with the Slack Web RPC API.

**Abstract away the dual-API access into an underlying class that can be used by other programs**
- TODO: review and verify that all ISB proprietary stuff is removed from SlackRTM class

**Add ResponseCache class - based on identical input, cache with time/hit count/size expire logic**
- For a future version (maybe).

**Update API documentation to RDoc standards**

**Bundle and distribute on rubygems.org**
- Need to learn how to use 

**Refactor, refactor, refactor...**
- Always & Often