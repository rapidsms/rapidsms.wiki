# Scheduling Engine #

The router is currently in [active development](https://github.com/rapidsms/rapidsms/tree/feature/new-routing).  When the ``runrouter`` process is removed, there will need to be a new method for asynchronous schedling.

## Related Reading ##

* [Proposal: replace contrib.scheduler with django-scheduler and use celery for polling backends](https://groups.google.com/forum/?fromgroups=#!topic/rapidsms/KUGoVAsx5ew)
* [Outbound Scheduling](http://groups.google.com/group/rapidsms/t/98fc6189d302dade)
* [Router Decoupling](https://github.com/rapidsms/rapidsms/wiki/Router-decoupling-and-HTTP-message-processing)

## Basic Idea ##
Making a clean API for scheduling in rapidsms.contrib.scheduler, allow people to use different "engines" as dependent libraries (celery, APScheduler, etc.)

## Related code ##
* "APScheduler":http://packages.python.org/APScheduler/
* "django-scheduler":http://github.com/dimagi/django-scheduler
* "django-cron":https://github.com/reavis/django-cron
* "rq-scheduler":https://github.com/ui/rq-scheduler
* "miyamoto":https://github.com/progrium/miyamoto