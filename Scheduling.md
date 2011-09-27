# Scheduling Engine #

The router is currently in active development <https://github.com/rapidsms/rapidsms/wiki/Router-decoupling-and-HTTP-message-processing>.  If/when the runrouter process is deprecated, there will need to be a new method for asynchronous tasking, referred to in the following a few Google group posts:

## Main Thread ##

"Outbound Scheduling":http://groups.google.com/group/rapidsms/t/98fc6189d302dade

## Related reading ##
* "pygsm-gateway - a better model for integrating non-HTTP backends with RapidSMS":http://groups.google.com/group/rapidsms/browse_thread/thread/a146763b79421efb
* "PROPOSAL: make Message model core and re-org backends, router":http://groups.google.com/group/rapidsms/browse_thread/thread/86762d1b2fcb714f
* "An alternative router -- rapidsms-threadless-router":http://groups.google.com/group/rapidsms/browse_thread/thread/b6059e8082fb2a0f
* "Router vs HttpRouter":http://groups.google.com/group/rapidsms/browse_thread/thread/93102552025597ae
* "Router Decoupling and HTTP Message Processing":http://groups.google.com/group/rapidsms/browse_thread/thread/18b053d468e699f3

## Basic Idea ##
Making a clean API for scheduling in rapidsms.contrib.scheduler, allow people to use different "engines" as dependent libraries (celery, APScheduler, etc.)

## Related code ##
* "APScheduler":http://packages.python.org/APScheduler/
* "django-scheduler":http://github.com/dimagi/django-scheduler
* "django-cron":https://github.com/reavis/django-cron