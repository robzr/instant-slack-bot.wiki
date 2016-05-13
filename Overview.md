### InstantSlackBot::Master
A single instance of **InstantSlackBot::Master** is instantiated 
- Establishes and maintains connections to the Slack Web RPC and RTM APIs
- Multithreaded, event driven, queue based design
- One or more Bot instances can be registered with one Master instance
- TODO: registry in master for sharing other instances/resources amongst bots

### InstantSlackBot::Bot
One or more instances of **InstantSlackBot::Bot** (or an inherited class) are created for a set of conditions and a corresponding action.
- A Bot instance simply needs one or more *conditions* and one *action*.  When the *conditions* are met, the *action* is taken.
- When multiple *conditions* are used, they are evaluated using boolean OR logic, however AND logic can be used with the :condition_logic option passed to either a Bot or a Master (which would make it default for all Bots)
- *Conditions* & *actions* can be as simple as text strings or regular expressions, Procs (Lambdas), passed Methods or an inherited Bot Class. 
- TODO: add blocks, registering all API events, multithread multiple actions
- TODO: convert bot to single instance registered to one or more API events?
- TODO: make bot class transparent?  convert to simply registering a method w/ master 

### **InstantSlackBot::AutoLoader**
**InstantSlackBot::AutoLoader** can be used along with an instance of Master to monitor a directory/glob for file system events.
- Bot instances dynamically load, reload or unload based on file changes, updates, or deletions.
- Simplifies development testing and deployment.

### **InstantSlackBot::Callback**
Simplifies creation & handling of Slack postable callback URLs. 
- Webrick HTTP server runs in a dedicated background thread.
- Methods for simplifying responses With static content, Slack interaction, string (static webpage) or Proc
- TODO add block support, method registration/mix-in interaction