## Convener
Bobby Buten (@juicyraoul)

## Notes
* Don't use verbs, EVER ...
* ... but if you really want to use a verb, make it a noun by putting an -er on the end of it (e.g., /build/ becomes /builder/ or /calculate/ becomes /calculator/).
* You _can_ use verbs in conjunction with other resources to create multipurpose HTTP methods. So doing something like GET /profile/_build and GET /profile/_merge allows you to use GET in a way that provides different responses ...
* ... but just because you can do something doesn't mean you should. 
* Hypermedia makes some of this mute, but most clients aren't ready, and may never be, for hypermedia. 
* Don't create resources for things like /sync/ (nobody likes a /syncer/) just handle this with RPC.
* Use the query string for queries, it is called the query string for a reason (so no /searcher/ resources).