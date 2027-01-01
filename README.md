Software engineer working on JavaScript and TypeScript infrastructure. Based in Karachi, Pakistan (UTC+5), available for remote and EOR arrangements.

I work on the parts of a system that are load-bearing and unglamorous: build tooling, type-level correctness, runtime performance, and the developer-facing surfaces of AI tooling.

**Stack:** TypeScript, Node.js, React, Next.js. Python for reading and small tooling.

---

### Projects

- **[benchguard](https://github.com/shahzainshafique/benchguard)** ([npm](https://www.npmjs.com/package/benchguard)): finds the lines in your code that get slow as your data grows, using the tests you already have. Run `npx benchguard scan` in any project with tests.
- **[Relay](https://shahzainshafique.github.io/relay/)**: a browser game with a daily obstacle course that its players build together. You get one real run a day, then you set a trap for everyone after you. [Play the demo](https://shahzainshafique.github.io/relay/), where the other players are bots, or [today's real course](https://relay-game-iota.vercel.app/).
- **[BookMyDoc](https://github.com/shahzainshafique/BookMyDoc)**: a doctor appointment app with booking, video visits, live chat and lab reports. React, Node.js, MongoDB and LiveKit. Run `npm run demo` to try it on your computer.

---

### Write-ups

- [I scanned 168 popular npm packages for slow code](https://shahzainshafique.github.io/blog/posts/slow-code-in-npm-packages.html) (January 2027)

More on [my blog](https://shahzainshafique.github.io/blog/).

---

### Open source contributions

| Project | Contribution | Status |
|---|---|---|
| [jsonata](https://github.com/jsonata-js/jsonata) | Makes `$distinct` fast on long lists: 50,000 different IDs go from about 5 seconds to under 0.01. ([#949](https://github.com/jsonata-js/jsonata/pull/949)) | In review |
| [natural](https://github.com/NaturalNode/natural) | Makes `normalize()` run in linear time. ([#847](https://github.com/NaturalNode/natural/pull/847)) | In review |
| [ansvisor](https://github.com/ansvisor/ansvisor) | Optimized brand result checks by replacing an expensive `COUNT(*)` scan with a boolean existence query that stops at the first match, reducing ~16,500 buffer reads to 2. ([#789](https://github.com/ansvisor/ansvisor/pull/789)) | Merged |
| [ansvisor](https://github.com/ansvisor/ansvisor) | Fixed slug collisions by transliterating non-ASCII characters before stripping, centralized the logic in a shared helper, and added coverage for Turkish and other accented characters without backfilling existing slugs. ([#763](https://github.com/ansvisor/ansvisor/pull/763)) | Merged |
| [ansvisor](https://github.com/ansvisor/ansvisor) | Fixed merchant domain extraction for scheme-less URLs so shopping cards are grouped correctly. ([#888](https://github.com/ansvisor/ansvisor/pull/888)) | Merged |
| [ansvisor](https://github.com/ansvisor/ansvisor) | Made concurrent refreshes of a brand's citation rollups run one at a time. ([#1131](https://github.com/ansvisor/ansvisor/pull/1131)) | Merged |
| [elmo](https://github.com/elmohq/elmo) | Added unit tests for the response highlighting helpers. ([#1070](https://github.com/elmohq/elmo/pull/1070)) | Merged |
| [hummingbird-react](https://github.com/hummingbirdui/hummingbird-react) | Adds a Skeleton component for loading placeholders. ([#29](https://github.com/hummingbirdui/hummingbird-react/pull/29)) | In review |
| [kana-dojo](https://github.com/lingdojo/kana-dojo) | Added a new video game quote. ([#28913](https://github.com/lingdojo/kana-dojo/pull/28913)) | Merged |

Review participation and smaller fixes are visible in my [public activity](https://github.com/shahzainshafique?tab=overview).

---

### Contact

[Email](mailto:shahzainshafique1@yahoo.com) · [LinkedIn](https://www.linkedin.com/in/shahzainshafique/) · [Website](https://shahzainshafique.github.io/)

Open to conversations about software engineering projects.
