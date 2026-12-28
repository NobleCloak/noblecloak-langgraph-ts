---
'@noblecloak/langgraph': patch
---

The adapter's dependency on `@noblecloak/client` is the range `>=0.13.1 <0.21.0` instead of `>=0.13.1 <0.19.0`, so it accepts `@noblecloak/client` up to 0.20 (contract rev 23) and an application on client 0.19 or 0.20 gets one copy. Built and tested against `@noblecloak/client` 0.20.0 and `@noblecloak/spec` 0.17.0. The adapter's code and API are unchanged, and it does not add support for the features new in contract rev 22 and 23.
