* 2011/12/31th: _searchLinksInHTML after load HTML, for Links in loaded HTML
* 2011/12/31th: extend settings with 'exclude'
* 2011/12/30th: for scin object use only $.scin, not $.fn.scin
* 2011/11/14th: use $(window).on('load',_start) for ensure first page is full loaded including graphics
* 2011/11/14th: use on() to bind events - needs jquery 1.7
* 2011/11/13th use additional 'mousedown' event for page loading for slow mouse clicks, but redirect and return false for 'click' event anyway
* 2011/11/13th show the ajax content (call _showPreLoaded()) even after all imgs are loaded for this content (z == 0)