####Design Goals
- Make creating a Slack bot as simple as possible without sacrificing functionality
- Leave as much of the native Slack API as accessible as possible
- Maintain consistency with established Ruby API conventions
- Maximize responsiveness via multithreaded queue-based architecture

#### [Architecture](Architecture) is an overview of InstantSlackBot Classes

#### [HOWTO](HOWTO) walks through some example Bots

#### [Short Examples](Short-Examples) details quick example implementations (TODO)

#### Status - Alpha
InstantSlackBot works, and the API is roughly set, but more refinement is needed to meet the Design Goals as closely as possible.

#### [TODO](TODO) is an ongoing list of functionality to be added/altered

#### License & Credits
The InstantSlackBot::SlackRTM class is based on [Rémi Delhaye's slack-rtm-api gem](https://github.com/rdlh/slack-rtm-api)

InstantSlackBot is released under the [MIT License] (https://en.wikipedia.org/wiki/MIT_License):
```
The MIT License (MIT)

Copyright (c) 2016 Rob Zwissler

Permission is hereby granted, free of charge, to any person obtaining a copy of
this software and associated documentation files (the "Software"), to deal in
the Software without restriction, including without limitation the rights to
use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies
of the Software, and to permit persons to whom the Software is furnished to do
so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```