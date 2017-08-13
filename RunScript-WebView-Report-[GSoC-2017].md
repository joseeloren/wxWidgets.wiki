# RunScript WebView Report [GSoC 2017]
> How to configure Makefile on GTK for WebKit2?

`../configure --with-gtk=3`

***
> Why we didn't do an asynchronous method?

Because it exists on GTK, on OSX we have to change backport (we are using a deprecated one, now) to WKWebView and on IE6-7 it doesn't exist at all. See references below.

***
> Has OSX execution limits?

Yes, It has. See https://stackoverflow.com/questions/7388743/stringbyevaluatingjavascriptfromstring-doesnt-always-seem-to-work#answer-7389032 

## References
### Asynchronous and synchronous
* Synchronous OSX (deprecated): https://developer.apple.com/documentation/uikit/uiwebview/1617963-stringbyevaluatingjavascriptfrom?language=objc
* Asynchronous OSX: https://developer.apple.com/documentation/webkit/wkwebview/1415017-evaluatejavascript?language=objc
* Asynchronous GTK (also used for synchronous): https://webkitgtk.org/reference/webkit2gtk/stable/WebKitWebView.html#webkit-web-view-run-javascript
* Asynchronous GTK callback:https://webkitgtk.org/reference/webkit2gtk/stable/WebKitWebView.html#webkit-web-view-run-javascript-finish