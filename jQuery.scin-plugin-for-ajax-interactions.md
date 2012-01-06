* Minimize disturbing page load or lazy img render effects with "unobtrusive Javascript".
* Preload HTML content and enhance page loading and changing.
* The user should not intercepted with network circles and loading time.

The user should not intercepted with network circles and loading time. The Javascript is unobtrusive, if JS is not available the website is working anyway with the common doing.

## abstract:
The network circle time should overlayed with the watch and read time.

The waiting time (for the network circle) should decrease approximately to a view milliseconds by preloading content to the client. If the DOM tree is loaded, preloading starts for available anchors, while the user read or use the current content. After img, content, thumbs are loaded the Javascript and CSS performance time is done in minor milliseconds.
The layout build has no flickering and is not disturbed.

## approach:
1. It search for all anchors
2. It load HTML content for the found anchors
3. Site changing is fast only client-side with JS/CSS without network cycles

### more stuff:
* [http://www.kometschuh.de/scin.html](http://www.kometschuh.de/scin.html)
* [http://www.kometschuh.de/technical%20jQuery.scin.pdf](http://www.kometschuh.de/technical%20jQuery.scin.pdf)