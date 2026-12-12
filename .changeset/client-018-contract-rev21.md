---
'@noblecloak/langgraph': patch
---

The adapter's dependency on `@noblecloak/client` is the range `>=0.13.1 <0.19.0` instead of `>=0.13.1 <0.15.0`, so it accepts `@noblecloak/client` up to 0.18 (contract rev 21) and an application on a client 0.15 through 0.18 gets one copy. Built and tested against `@noblecloak/client` 0.18.0 and `@noblecloak/spec` 0.15.0. Contract rev 21 is additive (approval tags, `created_by=owned`, names on an approval, and `FeatureNotServedError`); no API or behaviour change in the adapter.
