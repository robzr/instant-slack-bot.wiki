An instance of **InstantSlackBot::Master** maintains connections to the Slack Web RPC and RTM APIs, acts as the top level receipient of messages and routes them appropriately.
- Master is heavily multithreaded and uses Queues for sending & receiving messages to dedicated threads for listening and sending on each API
- Master launches a new thread each time a Bot evaluates a condition or responds with an action to prevent blocking and unnecessarily slow response

An instance of **InstantSlackBot::Bot** (or an inherited class) is created for each set of conditions and corresponding actions.  This instance is then registered with the Master instance.
- A minimal Bot instance simply needs one or more **conditions** and one **action**.  When the **conditions** are met, the **action** is launched.
- When multiple conditions are used, they are evaluated using boolean OR logic, however AND logic can be used with the :condition_logic option passed to either a Bot or a Master (which would make it default for all Bots)
