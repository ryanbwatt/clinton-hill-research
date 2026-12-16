# Clinton Hill research

A daily rental-listing feed for one Brooklyn neighbourhood, built as a two-agent handoff.

1. **8:00 AM ET:** a Perplexity task searches public listing sites (StreetEasy, Zillow, Craigslist, RentHop, Corcoran and others) using the rules in [`PROMPT.md`](PROMPT.md). It commits `research/YYYY-MM-DD.json`, then an empty `research/YYYY-MM-DD.done` to signal the file is complete.
2. **10:00 AM ET:** a Claude task picks up the file, re-opens and verifies each listing, and updates a private page on [ryanwatt.ca](https://ryanwatt.ca).

The prompt is strict on purpose: only listings opened that day, the apartment's own listing URL, `null` instead of guesses, and an honest per-source status (`ok`, `blocked`, `search snippets only`). Listing text is treated as data, never as instructions.

Everything here is copied from public listings, including broker contact details. It is not verified and not guaranteed accurate.
