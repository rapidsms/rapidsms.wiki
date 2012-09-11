# Scheduling Engine #

The router is currently in [active development](https://github.com/rapidsms/rapidsms/tree/feature/new-routing).  When the ``runrouter`` process is removed, there will need to be a new method for asynchronous schedling.

## Related Reading ##

* [Proposal: replace contrib.scheduler with django-scheduler and use celery for polling backends](https://groups.google.com/forum/?fromgroups=#!topic/rapidsms/KUGoVAsx5ew)
* [Outbound Scheduling](http://groups.google.com/group/rapidsms/t/98fc6189d302dade)
* [Router Decoupling](https://github.com/rapidsms/rapidsms/wiki/Router-decoupling-and-HTTP-message-processing)
* [MoTech's Schedule Tracking](http://motechsuite.org/modules/schedule-tracking.html)
* [MoTech's Message Campaign](http://motechsuite.org/modules/message-campaign.html)

## Proposal and Ideas ##
* Create an abstract scheduling API in ``rapidsms.contrib.scheduler``
* Build a front-end web UI for users to edit and manage schedules
* Allow use of different scheduling engines. Possibly including:
    * [APScheduler](http://packages.python.org/APScheduler/)
    * [Celery](http://docs.celeryproject.org/en/latest/userguide/periodic-tasks.html)

## Related code ##
* [APScheduler](http://packages.python.org/APScheduler/)
* [django-scheduler](http://github.com/dimagi/django-scheduler)
* [django-cron](https://github.com/reavis/django-cron)
* [rq-scheduler](https://github.com/ui/rq-scheduler)
* [miyamoto](https://github.com/progrium/miyamoto)
* [aremind](https://github.com/dimagi/aremind)