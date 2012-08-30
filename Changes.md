## New Features
Version 0.9.2.x
* objects-mapping: no parent div is needed, use .replaceWith() instead display:none/display:block
* rename settings and interfaces for better readability

Version 0.9.1.x
* trigger bind on document (monitoring concept)

## Changes
version 0.9.2.1
* 2012-08-18: deprecated: settings.ajaxFindInUrl -> use the same string as jQuery selector, it's the Container
* 2012-08-18: rename: settings.ajaxUrlString in settings.Location
* 2012-08-18: rename: settings.ajaxTag in settings.Anchor

version 0.9.2.0
* 2012-08-18: use jQuery selector as container-selector ($.fn.skin instead $.skin)
* 2012-08-18: rename: settings.ajaxContainer in settings.ajaxFindInUrl
* 2012-08-18: rename: settings.ajaxURL in settings.ajaxUrlString
* 2012-08-18: rename: settings.ajaxAnchors in settings.ajaxTag
* 2012/07/19: object-mapping: store preloaded HTML content in objects and append to document if needed
* -> object-mapping: use .replaceWith() instead display:none/display:block
* -> object-mapping: no parent div is needed
* 2012/07/19: rename function searchLinksInArray() in loadNext()
* 2012/07/19: rename function searchLinksInHTML() in scanHTML()
* 2012/07/19: add $.fn.outerHTML(). Missing function in jQuery
* 2012/07/29: trigger: 'preLoadedLinks' (monitoring concept)
* 2012/07/30: trigger: 'allPreLoaded' (monitoring concept)

version 0.9.1.0
* 2011/11/13th: show the ajax content (call showPreLoaded()) even after all imgs are loaded for this content (z == 0)
* 2011/11/13th: use additional 'mousedown' event for page loading for slow mouse clicks, but redirect and return false for 'click' event anyway
* 2011/11/14th: use on() to bind events - needs jquery 1.7
* 2011/11/14th: use $(window).load() for ensure first page is full loaded including graphics
* 2012/07/14th: use event.preventDefault() instead return false
* 2012/07/14th: use custom events with .trigger() instead .setTimeout
* 2012/07/15th: set 'display':'none' only within settings.Container
* 2012/07/15th: rename function prelaodSwitch() in proxy()
* 2012/07/15th: trigger: event 'setActive' after window.load (monitoring concept)
* 2011/12/30th: for skin object use only $.skin, not $.fn.skin