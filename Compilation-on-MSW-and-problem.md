From Saturday 1st until Monday 3rd I have been dealing with OSX. But it was an easy task, now it returns a value on RunScript.

However, the rest of the time I have been dealing with MSW. I have a lot of information to get it work, but it doesn't. 

Basically, I know execScript MUST return a value to give it to Invoke (Invoke just invoke a function inside JS code).

How to test:
* Compile wxWidgets\build\mswwx_vc15.sln
* Compile webview_vc9.vcxproj
* Test webview.exe (Introduce whatever, it takes the js code from a string hardcode on .cpp)

Information:
* https://stackoverflow.com/questions/18342200/how-do-i-call-eval-in-ie-from-c
* https://www.codeproject.com/Questions/867336/How-do-I-get-the-return-value-of-IHTMLWindow-execS
* https://github.com/SeleniumHQ/selenium/blob/master/cpp/iedriver/Script.cpp#L492
