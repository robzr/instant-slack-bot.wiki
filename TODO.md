#### Make inheritence of Master#options consistent for all Bot#options (ex: :use_api)
- This is largely done, and use of options that overlap native Slack API functions is largely removed

### Standardize/simply access to Slack API for Bots
Need to work on this one a bit.  A few options are:
- Register the master object with the bot when the bot registers with the master (ie: master=(master)), this also allows for creation of @slack = @master.slack shortcut to hook into the Slack API
- Pass the master object as an argument to each bot hook. May be overly complex.
- Simply expect the Bot to use the full name of the Master instance. May be the simplest approach.

### Abstract away the dual-API access into an underlying class that can be used by other programs
- SlackRTM class has largely been seperated out, with all InstantSlackBot specific functionality removed
- Slack Web RPC API is already so simple, this may be unnecessary

### Add AutoLoader class - monitors directory, adds & removes methods based on files
- Will monitor, store directory contents in incl. checksums in a hash
- Upon detecting any file size/date changes, will re-scan for changes in the hash
- Upon detecting added/removed/different hashes, will unload/load appropriately

### Add ResponseCache class - based on identical input, cache with time/hit count/size expire logic
- This may or may not be worth the effort, and is not a high priority regardless

### Update API documentation to RDoc standards

### Bundle and distribute on rubygems.org
- Need to learn how to use 

### Refactor, refactor, refactor...
- Always & Often