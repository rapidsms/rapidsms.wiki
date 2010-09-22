This is a proposal to decouple/split up the RapidSMS route process in several key places and begin processing all SMSes in normal HTTP requests.  It is still largely under construction and does not represent an official plan for the project.

For more information, follow the corresponding thread on the rapidsms mailing list:
"groups.google.com/group/rapidsms/browse_thread/thread/18b053d468e699f3":http://groups.google.com/group/rapidsms/browse_thread/thread/18b053d468e699f3

To track the code (in progress), see:
"github.com/tobiasmcnulty/rapidsms-core-dev/compare/route-decouple":http://github.com/tobiasmcnulty/rapidsms-core-dev/compare/route-decouple

h2. Justification
* The route process as it currently stands is complicated; it includes a number of threads and the ways in which they interact is not always intuitive
* If the route process dies unexpectedly, all backends (and hence message processing) are brought offline
* Automated testing is difficult and inefficient, because the router (and all its threads) needs to be started/stopped for each test

h2. Proposal
* Separate each backend into its own process
* Backends communicate to RapidSMS core via HTTP; e.g., the backend process polls for messages and posts them to the configured Django URL
* Optionally remove the part of the backend that actually communicates with the modem (or whatever) from RapidSMS proper - make it live as an independent project
* Backends are implemented on the Django side as one URL per backend, which extracts the incoming message from the HTTP request and passes it to the router for handling (all of which happens the same thread)
* Backends manifest their own URL that handles outgoing messages and queues them up for delivery to the modem (or whatever)
* Test cases include a method to send messages to a test backend, which is simply a wrapper to TestClient.post with the appropriate URL
* During testing, outgoing messages are delivered to a test backend, much in the same way that mail is sent in Django currently (and can be intercepted/inspected from the test suite)

h2. Issues/Questions
* What to do with all the backends in rapidsms.backends?
* Can any of the backends currently in core be eliminated during the refactor?
* It could be cumbersome to create a separate HTTP server for each of these backends
* Should each backend live as its own project, external to RapidSMS, or remain integrated as part of the core?
* If you have multiple backends running on the same host, how are URLs and ports configured?

h2. Potential Implementations
(TBD)