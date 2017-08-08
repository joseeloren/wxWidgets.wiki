
Maarten: 
First try the normal stringify: if (typeof JSON !== 'undefined') 'use JSON.stringify'; else 'use fallback';

And you modified RunScriptWriteDOM. It was valid javascript, so it should still pass without the added backslashes. There might be a lot of code that works now, but will fail after your changes.
And if I remove the backslashes, the application crashes because an error event is thrown.


Yes, I mean:  m_browser->RunScript("document.write(\\\"Hello World!\\\");");
It should work with the original code:  m_browser->RunScript("document.write(\"Hello World!\");");
Like it did before

At the very least I would suggest on MSW and GTK making it a wxLogWarning rather than a wxLogError as it hasn't stopped the code from working but it is just that we can't format the return value correctly.