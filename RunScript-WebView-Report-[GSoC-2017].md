# RunScript WebView Report [GSoC 2017]
> How to configure Makefile on GTK for WebKit2?

`../configure --with-gtk=3`


Then, asking Steve I checked out webview_webkit.cpp and I started to work with webview_webkit2.cpp. I tried so many things and finally, I got it working. I did it asynchronously and synchronously. However, we took synchronous approach because on MSW there isn't a way to do it asynchronously. On OSX, asynchronous is also available but with WKWebView backport. Please see references below.

## References
### Asynchronous and synchronous
Synchronous OSX (deprecated): https://developer.apple.com/documentation/uikit/uiwebview/1617963-stringbyevaluatingjavascriptfrom?language=objc
Asynchronous OSX: https://developer.apple.com/documentation/webkit/wkwebview/1415017-evaluatejavascript?language=objc
Asynchronous GTK (also used for synchronous): https://webkitgtk.org/reference/webkit2gtk/stable/WebKitWebView.html#webkit-web-view-run-javascript
Asynchronous GTK callback:https://webkitgtk.org/reference/webkit2gtk/stable/WebKitWebView.html#webkit-web-view-run-javascript-finish