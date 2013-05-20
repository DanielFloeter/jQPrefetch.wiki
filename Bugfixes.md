Bugtracker:

* #004 (2013-05-20, v.0.9.2.2): set click Events for HTML new loaded with XHR
* #002 (2012-08-19, v.0.9.2.0): .ajax do not work with file Url, needs localhost-server url

Fixed:
* #003 (2012-09-30, v.0.9.2.2): Bug: sknContainer have to be wrapped if parent is body element. Bugfix: Use closest() if parent is body element.
* #001 (2012-08-18, v.0.9.2.0): Bug: Settings.ajaxContainer can only used for sibling nodes. Bugfix: Use .find instead of .filter in preload.