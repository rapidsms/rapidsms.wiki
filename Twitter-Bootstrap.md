This document proposes to use [Twitter Bootstrap](http://twitter.github.com/bootstrap/index.html) as a base framework for RapidSMS core and contrib templates.

# Motivation

Twitter Bootstrap provides a lot of useful base functionality (layouts, grids, responsive, buttons, icons, etc.). Adopting it in RapidSMS core will provide a better foundation for building apps without needing to write a lot of custom CSS. We can spend more time writing apps and less time writing HTML/CSS. This will also help set a common theme across apps.

# Outline

* Update all core/contrib templates to use base bootstrap css classes
* Move all core templates under ``templates/rapidsms`` to preserve namespace
* Create a base template that uses RapidSMS colors and look and feel
* Remove ``RAPIDSMS_TABS`` and use an inclusion template (e.g. "rapidsms/_nav_bar.html") to allow per-project customization of navigation items. Supply default ``_nav_bar.html`` template in rapidsms-project-template.
* Remove ``djtables``, since it's not actively maintained anymore. Replace with normal HTML markup.

# Questions

* Should ``djtables`` be replaced with another library?
* Twitter Bootstrap uses [LESS](http://twitter.github.com/bootstrap/extend.html) to simplify CSS management. Should we use LESS in RapidSMS to allow easier extension of styles?
* Is now an appropriate time to add a "skinnable" feature to the rapidsms contrib UIs, such that a different 'layout' template can be specified in settings.py?