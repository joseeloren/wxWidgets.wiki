Hi, I'm Jose from wxWidgets GSoC.
I have one question. Why do you think errors events are not good to notify an error on RunScript?
pbfordev@gmail.com (pbfordev@gmail.com)
Hi
what I meant was to report that something went with the script call back to the programmer, not just to the user.
BTW, if you were to use wxAutomationObject approach, be aware that when its Invoke() failes, it calls wxLogError() from inside.
This can be suppressed, if needed, as usual by using wxLogNull
I have to check it carefully
Because I have so many different ways to do it
So I don't know what to do
pbfordev@gmail.com (pbfordev@gmail.com)
* I meant to write "somethign went **wrong**" in the first sentence.
But how?
I mean, on wxLogError?
And if wxLog is not activated?
Handling errors could be better
pbfordev@gmail.com (pbfordev@gmail.com)
You can suppress all logging with wxLogNull, see here http://docs.wxwidgets.org/trunk/classwx_log_null.html
But where log are written?
pbfordev@gmail.com (pbfordev@gmail.com)
wxLogError() is the wxWidgets way of telling the user something went wrong
For example, on webview example is logged on a window
pbfordev@gmail.com (pbfordev@gmail.com)
In GUI programs, the error is reported in a modal dialog box, similar to MessageBox
webview example overrides the default log target
It creates a wxLogWindow which "takes over" the default reporting mechanism.
Try commeting out the line "new wxLogWindow(this, _("Logging"), true, false); " and see what happens. 😉
http://docs.wxwidgets.org/trunk/overview_log.html
You can learn more about wxWidgets logging system here:
But my mentors told me to do it by events
So IDK
Maybe we have to talk about this on the mailling list
pbfordev@gmail.com (pbfordev@gmail.com)
If he told you that, you should do that.
And perhaps supress the wxLogError possibly caused by wxAutomationObject, if you are going to use it
Sorry, I have to leave now.
Good bye.
pbfordev@gmail.com (pbfordev@gmail.com)
Buy see you soon and thank you
I will review that with my mentors