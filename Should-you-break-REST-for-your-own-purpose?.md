## Convener

Mike Baker

## Notes

* Motivating question was around GET requests with a payload, which some well-known APIs have started supporting
* Generally, this is seen as BAD
* The specs don't explicitly forbid it, but the way in which the specs are written can be interpreted to imply that you shouldn't do it
* There are potential payload size limitations as well
* Some network devices/software may drop a payload on a GET, such as a proxy, so you can't be certain it will always work
* You may think a particular request should be a GET, except that it needs a payload...
* ...but you can often rationalize a different "mindset/viewpoint" in which a POST makes sense also...
* ...so trying to adhere to the rules makes you a better API citizen
* A common use-case for a GET with a payload is search requests
* There was mention of using SEARCH instead of GET, since it's such a common use case...
* ...but there wasn't enough knowledge (in the group) regarding SEARCH in order to elaborate further...
* ...so using SEARCH may be a good option
