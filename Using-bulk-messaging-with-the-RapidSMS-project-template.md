Make a new virtualenv (I use ``virtualenvwrapper``, but you can use vanilla ``virtualenv`` too):

```
mkvirtualenv --distribute rapidsms_test_project
```

Install Django and use the RapidSMS project template:

```
pip install Django>=1.4
django-admin.py startproject --template=https://github.com/rapidsms/rapidsms-project-template/zipball/master --extension=py,rst rapidsms_test_project
```

Move into your new project directory:

```
cd rapidsms_test_project
```

Add ``django-celery`` and the RapidSMS bulk messaging branch to the requirements file:

```
diff --git a/requirements/base.txt b/requirements/base.txt
index 8e0ce3f..e13b421 100644
--- a/requirements/base.txt
+++ b/requirements/base.txt
@@ -1,2 +1,3 @@
 Django==1.4.3
-RapidSMS==0.11.0
+-e git+http://github.com/rapidsms/rapidsms.git@feature/bulk-messaging-api#egg=rapidsms
+django-celery==3.0.11
```

Install the requirements:

```
pip install -r requirements/base.txt
```

Configure your settings file to use ``DatabaseRouter``:

```
diff --git a/rapidsms_test_project/settings.py b/rapidsms_test_project/settings.py
index 7c80870..460e0ce 100644
--- a/rapidsms_test_project/settings.py
+++ b/rapidsms_test_project/settings.py
@@ -195,8 +195,14 @@ INSTALLED_APPS = (
     "rapidsms.contrib.registration",
     "rapidsms.contrib.scheduler",
     "rapidsms.contrib.echo",
+    "rapidsms.router.db",
+    "djcelery",
 )
 
+import djcelery
+djcelery.setup_loader()
+
+RAPIDSMS_ROUTER = "rapidsms.router.db.DatabaseRouter"
+
 INSTALLED_BACKENDS = {
     "message_tester": {
-        "ENGINE": "rapidsms.contrib.httptester.backend",
+        "ENGINE": "rapidsms.contrib.httptester.backend.HttpTesterCacheBackend",
     },
 }
```

Run ``syncdb`` to create the database:

```
python manage.py syncdb
```

Start the webserver with ``runserver``:

```
python manage.py runserver
```

In another shell (make sure to activate the same virtualenv), start the celery worker process:

```
workon rapidsms_test_project
python manage.py celeryd -lDEBUG
```

Now all messaging will be handled asynchronously via Celery and ``DatabaseRouter``. 