## Installing latest RapidSMS source for production

These tutorials are for installing the current active development branch RapidSMS of the core: http://github.com/rapidsms/rapidsms-core-dev using [virtualenv](http://iamzed.com/2009/05/07/a-primer-on-virtualenv/)

[[DebianBased]]

This the fastest and easiest way to get RapidSMS up and running and should work for Ubuntu, Debian, Mint and more.

[[InstallingOnMacOSX]]

This is for installing a production setup on Mac OS X using the Terminal.

[[Windows]]

Windows install tutorial, verified to work on Windows 7+Cygwin

[[ExistingDjango]]

How to install RapidSMS to work with an existing Django project

[[RapidSMS_XForms]]
Getting a base RapidSMS and XForms install working

[[ Others ]]

http://roballen101.posterous.com/installing-rapidsms-from-scratch-oct-2010

## Instructions for using an App that is not a contrib app in RapidSMS

These tutorials are for the current active development branch RapidSMS of the core: http://github.com/rapidsms/rapidsms-core-dev

If you have additional apps (other than those already added by the default configuration in settings.py):

1 - clone or copy each of your apps' directories in your project directory alongside manage.py, settings.py, etc. For example:
```
cd myproject
git clone git://github.com/myuser/my-rapidsms-app.git myapp
git clone git://github.com/myfriend/herapp.git
```
This is some code:
```python
  def fooBar():
    return False
```
