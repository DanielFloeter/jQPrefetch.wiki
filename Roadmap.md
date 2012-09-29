* settings: preventPreloading, but store HTML-objects if clicked: links which clickt more than twice have to load only once (added: 2012/08/18)
* add controller for user events and events from View; MVC concept (added: 2012/08/12)
* statistic counter, in cache, pass-throughs (added: 2012/08/09)
* link-in-link depth (added: 2012/08/08)
* link-in-links; append to mapper array (added: 2012/08/12)
* preloading steps (added: 2012/08/08)

started:
* monitoring concept (added: 2012/07/29)
* mapping objects (added: 2012/07/29)



TODOs:
* use same class name in navigation as page name (settings.ajaxTags). It do not work with index!
* show preload-image for state Link and loading
* indicats after scanHTML(). (It means all visible/reachable links were ready for use interactions). It was called after window.load!
* -> Decision: Check if clicked link is in aLink-array, e.g. with link-in-links? ( after/while throw the setAcitve-event window.load.)
* additional for existing .replaceWith, new .append
* call handler, own urls, urls in a array (use with DBs)