Welcome to the riskprofiler-cms wiki!

Tasks:

* create our own docker image on docker hub
  * has the plugins (e.g. static site export)
* test manual site and static HTML export
* test build process with site export file (i.e. import the site automagically)
* test on GitHub pages
* look at automating the import/export processes

Questions: 

* is the personal WordPress more convenient than a shared install in the DEV/STAGE environment
* WordPress's built-in export/import, or 3rd-party plugins like [UpdraftPlus](https://en-ca.wordpress.org/plugins/updraftplus/) or others?
    * Example: [7 Best WordPress Backup Plugins Compared (Pros and Cons)](https://www.wpbeginner.com/plugins/7-best-wordpress-backup-plugins-compared-pros-and-cons/) (and many other similar lists out there.)

Design diagram:

* Direct view: https://app.diagrams.net/?src=about#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FOpenDRR%2Friskprofiler-cms%2Fmain%2Fdocs%2Friskprofiler-cms.drawio

Notes to self:

* `docker compose up`
* `docker compose up wpcli` for quickly test after changing the `wpcli` service settings
* `docker compose down -v`
* Work being done in the experimental `automation-wip` branch

Target finish date: June 3, 2021 (Sprint 35)
