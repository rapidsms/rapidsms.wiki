# Scheduling Engine #

The router is currently in [active development](https://github.com/rapidsms/rapidsms/tree/feature/new-routing).  When the ``runrouter`` process is removed, there will need to be a new method for asynchronous schedling.

## Related Reading ##

* [Proposal: replace contrib.scheduler with django-scheduler and use celery for polling backends](https://groups.google.com/forum/?fromgroups=#!topic/rapidsms/KUGoVAsx5ew)
* [Outbound Scheduling](http://groups.google.com/group/rapidsms/t/98fc6189d302dade)
* [Router Decoupling](https://github.com/rapidsms/rapidsms/wiki/Router-decoupling-and-HTTP-message-processing)
* [MoTech's Schedule Tracking](http://motechsuite.org/modules/schedule-tracking.html)
* [MoTech's Message Campaign](http://motechsuite.org/modules/message-campaign.html)

## Proposal and Ideas ##
* Create an abstract scheduling API in ``rapidsms.contrib.scheduler``.
* Use [django-scheduler](http://github.com/dimagi/django-scheduler) as a starting point to refactor ``rapidsms.contrib.scheduler``.
* Encapsulate all scheduling logic within ``rapidsms.contrib.scheduler`` and rely on a "heartbeat" to invoke tasks, so cron, Celery, etc., can all be used to run the heartbeat.
* Allow use of different scheduling engines. Possibly including:
    * [APScheduler](http://packages.python.org/APScheduler/)
    * [Celery](http://docs.celeryproject.org/en/latest/userguide/periodic-tasks.html)
* Provide a management command to manually invoke heartbeat so that ``rapidsms.contrib.scheduler`` could be used with ``cron``.
* Split scheduling backends into apps:
    * ``rapidsms.contrib.scheduler.celery`` - contains ``tasks.py``
    * ``rapidsms.contrib.scheduler.ap``
* Build a front-end web UI for users to edit and manage schedules

## Alternate Proposal: Just use Celery ##

* Rather than trying to provide a wrapper around other schedulers, just assume [Celery](http://docs.celeryproject.org/en/latest/userguide/periodic-tasks.html) for simplicity.
* Celery is widely used. It's reliable and has most of the features sites need.
* The CeleryRouter (``rapidsms.router.celery``) already uses Celery.
* Celery can be a little hard to get started with. We can add some documentation for getting started with Celery.
* [django-celery](http://pypi.python.org/pypi/django-celery) supports using a Django database to schedule periodic tasks, which allows using the Django admin to configure them.

## Questions ##

* Will the proposed functionality provide enough flexibility to run on the majority of app-based hosting providers (heroku, etc.)?
* Should we expose the scheduling heartbeat through a URL endpoint?
* Would it be more flexible (and cleaner?) to use [Django signals](https://docs.djangoproject.com/en/dev/topics/signals/) rather than hard-coded Python paths for schedules?

## Related code ##
* [APScheduler](http://packages.python.org/APScheduler/)
* [django-scheduler](http://github.com/dimagi/django-scheduler)
* [django-cron](https://github.com/reavis/django-cron)
* [rq-scheduler](https://github.com/ui/rq-scheduler)
* [miyamoto](https://github.com/progrium/miyamoto)
* [aremind](https://github.com/dimagi/aremind)