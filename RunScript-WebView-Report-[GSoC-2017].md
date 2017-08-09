# RunScript WebView Report [GSoC 2017]
## June 2017
I started to get in touch with RunScript implementation. Firstly, I didn't know where I have to change the code so I did it on webview_webkit.cpp. Also, I realized that it weren't compiling with WebKit2. With Mariano's help, we added a flag to configure to get it working (because WebKit2 just works on GTK3):
`../configure --with-gtk=3`