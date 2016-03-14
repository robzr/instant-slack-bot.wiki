An instance of **InstantSlackBot::Master** is created, which establishes and maintains connections to the Slack Web RPC and RTM APIs, and:
- Receives and routes messages appropriately using queues
- Is multithreaded with dedicated threads for each API message queue
- Launches a new thread each time a Bot evaluates a condition or responds with an action to prevent blocking and to minimize response latency

An instance of **InstantSlackBot::Bot** (or an inherited class) is created for each set of conditions and corresponding action, and:
- Registers with an instance of **Master** - multiple Bots can register to a single Master to share connections
- Simply needs one or more *conditions* and one *action*.  When the *conditions* are met, the *action* is taken.
- When multiple *conditions* are used, they are evaluated using boolean OR logic, however AND logic can be used with the :condition_logic option passed to either a Bot or a Master (which would make it default for all Bots)
- *Conditions* & *actions* can be as simple as text strings or regular expressions, or dedicated Procs (Lambdas), Methods or even an inherited Class.

An instance of **InstantSlackBot::AutoLoader** can monitor a directory for Bot modules to dynamically load and unload.
- Not ready yet
