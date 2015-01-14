Roadmap:
* Empty cache (2015/01/14)
* Deactivate prefetch (2015/01/14)
* Use WebStorage for persistant storage
* Settings: preventPreloading, but store HTML-objects if clicked: links which clickt more than twice have to load only once (added: 2012/08/18)
* Add controller for user events and events from View; MVC concept (added: 2012/08/12)
* Statistic/counter, in cache, pass-throughs (added: 2012/08/09)
* Link-in-link depth (added: 2012/08/08)
* Link-in-links; append to mapper array (added: 2012/08/12)
* Preloading steps (added: 2012/08/08)

started:
* Monitoring concept: Optionally presenting custom UI (added: 2012/07/29)
* Caching object (added: 2012/07/29)



TODOs:
* Performance test-tool PlugIn
* Wordpress PlugIn
* Better documentation (Blog)
* Use same class name in navigation as page name (settings.ajaxTags). It do not work with index!
* Show preload-image for state Link and loading
* Indicats after scanHTML(). (It means all visible/reachable links were ready for use interactions). It was called after window.load!
* Settings: Check if clicked link is in aLink-array, e.g. with link-in-links? ( after/while throw the setAcitve-event window.load.)
* Additional for existing .replaceWith, new .append
* Call handler, own urls, urls in a array (use with DBs)