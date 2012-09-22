## Ajax Functionality
settings.AjaxAnchor = html tag name, commonly an anchor

settings.AjaxHref = hyper reference to build with settings.AjaxAnchor a link

(link = settings.AjaxAnchor + settings.AjaxHref)

settings.AjaxContainer = jQuery selector find and replaceWith current

### Ajax = settings.AjaxAnchor + settings.AjaxHref + settings.AjaxContainer

## Public Interfaces:
Trigger bind on document:
* allPreLoaded
* preLoadedLinks