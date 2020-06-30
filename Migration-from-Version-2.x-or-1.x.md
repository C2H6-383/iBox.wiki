For updating from Version 2.x or 1.x,  you have to consider the following things:

* you can install the package via NPM or Yarn
* you can not give an options object when the iBox gets instantiatet.

## Changes

The following functions got removed or renamed:

* **loader_show** and **loader_hide** - you can control the content and loader visibility with *content_show*, *content_hide* and *content_display*

* **event_listener_custom_add** has been renamed to *event_add*

* **event_listener_custom_remove** has been removed, because it did not work very well

* **closeLink**, **closeIt** and **closeEvent** have been removed or merged into *close()*

The following custom events got removed or renamed:

* **onclosing** and **onclosed** got renamed and merged to *close*, because the close transition is now managed via CSS transitions and can not be monitored so easily

* **onopening** and **onopened** got renamed and merged to *open*, because the open transition is now managed via CSS transitions and can not be monitored so easily

* **onasynccontentloading** got renamed to *content_asnyc_loading*

* **onasynccontentloaded** got renamed to *content_async_loaded*

* *destroy* and *create* events got added