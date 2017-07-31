
Maarten: 
You don't need to call pScrip and document->release(). This is done automatically by ~wxCOMPtr.
First try the normal stringify: if (typeof JSON !== 'undefined') 'use JSON.stringify'; else 'use fallback';
I would still check if result.vt==VT_BSTR before accessing result.bstrVal.

And you modified RunScriptWriteDOM. It was valid javascript, so it should still pass without the added backslashes. There might be a lot of code that works now, but will fail after your changes.
And if I remove the backslashes, the application crashes because an error event is thrown.


Yes, I mean:  m_browser->RunScript("document.write(\\\"Hello World!\\\");");
It should work with the original code:  m_browser->RunScript("document.write(\"Hello World!\");");
Like it did before