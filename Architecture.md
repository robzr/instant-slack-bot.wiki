### InstantSlackBot::Master
A single instance of **InstantSlackBot::Master** is created, which establishes and maintains connections to the Slack Web RPC and RTM APIs, as well as:
- Receives and routes messages appropriately using queues
- Is multithreaded with dedicated threads for each API message queue
- Launches a new thread each time a Bot evaluates a condition or responds with an action to prevent blocking and to minimize response latency

### InstantSlackBot::Bot
One or more instances of **InstantSlackBot::Bot** (or an inherited class) are created for each set of conditions plus a corresponding action:
- Create and register a Bot instance with an instance of **Master** - multiple Bots can register to a single Master to share the API connections.
- A Bot instance simply needs one or more *conditions* and one *action*.  When the *conditions* are met, the *action* is taken.
- When multiple *conditions* are used, they are evaluated using boolean OR logic, however AND logic can be used with the :condition_logic option passed to either a Bot or a Master (which would make it default for all Bots)
- *Conditions* & *actions* can be as simple as text strings or regular expressions, or dedicated Procs (Lambdas), Methods or an instance of an inherited Bot Class.

### **InstantSlackBot::AutoLoader**
An instance of **InstantSlackBot::AutoLoader** can be used in conjunction with a Master instance, and will monitor a directory for Bot modules to dynamically load and unload.
- New module files are loaded, removed module files are unloaded, changed module files are unloaded and then loaded.

### **InstantSlackBot::Callback**
An instance of **InstantSlackBot::Callback** can be instantiated and used in a Bot in order to provide URLs and clickback tracking/response.
- Upon instantiation, a Webrick HTTP server is run in a dedicated background thread.
- Registering a callback will returns a unique URL that can be posted in a bot message.
- The callback action can be a string (static webpage) or Lambda which can reply to chat messages, generate dynamic HTML, etc.