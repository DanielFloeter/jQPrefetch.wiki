## New Core Features
Version 0.9.2.x
* Update Url/location
* (Convert images to dataUrl) temp. not supported
* (Caching object: Use loacalStorage if supported. Use the Caching object as fallback) temp. not supported
* Caching object: No parent div is needed and use .replaceWith() instead display:none/display:block
* Rename settings And interfaces for better readability

Version 0.9.1.x
* Trigger bind on document (monitoring concept)

#### Changes
version 0.9.2.3
* 2014-01-07: Update Url/location
* 2014-01-07: Event listener for the Url/location change (browser- or mouse forward-/ backward buttons)
* 2014-01-07: New Setting "pageExtension" (adjustmen for PHP, Aspx, no extension, ...)
* 2013-05-20: Convert images to dataUrl
* 2013-05-20: Don't store in WebStorage. Use WebStorage only for persistant storage.
* 2012-12-10: Caching Object: Use localStorage

version 0.9.2.2
* 2012-09-30: Use closest() instead of find() if sknContainer have only body as parent

version 0.9.2.1
* 2012-08-18: Deprecated: settings.ajaxFindInUrl -> use the same string as jQuery selector, it's the Container
* 2012-08-18: Rename: settings.ajaxUrlString in settings.ajaxHref
* 2012-08-18: Rename: settings.ajaxTag in settings.ajaxAnchor

version 0.9.2.0
* 2012-08-18: Use jQuery selector as container-selector ($.fn.skin instead $.skin)
* 2012-08-18: Rename: settings.ajaxFindInUrl in settings.ajaxContainer
* 2012/07/19: Caching Object: store preloaded HTML content in a Array-objects and append to document if needed
* -> Caching object: use .replaceWith() instead display:none/display:block
* -> Caching object: no parent div is needed
* 2012/07/19: Rename function searchLinksInArray() in loadNext()
* 2012/07/19: Rename function searchLinksInHTML() in scanHTML()
* 2012/07/19: Add $.fn.outerHTML(). Missing function in jQuery
* 2012/07/29: Trigger: 'preLoadedLinks' (monitoring concept)
* 2012/07/30: Trigger: 'allPreLoaded' (monitoring concept)

version 0.9.1.0
* 2011/11/13th: Show the ajax content (call showPreLoaded()) even after all imgs are loaded for this content (z == 0)
* 2011/11/13th: Use additional 'mousedown' event for page loading for slow mouse clicks, but redirect and return false for 'click' event anyway
* 2011/11/14th: Use on() to bind events - needs jquery 1.7
* 2011/11/14th: Use $(window).load() for ensure first page is full loaded including graphics
* 2012/07/14th: Use event.preventDefault() instead return false
* 2012/07/14th: Use custom events with .trigger() instead .setTimeout
* 2012/07/15th: Set 'display':'none' only within settings.Container
* 2012/07/15th: Rename function prelaodSwitch() in proxy()
* 2012/07/15th: Trigger: event 'setActive' after window.load (monitoring concept)
* 2011/12/30th: For skin object use only $.skin, not $.fn.skin