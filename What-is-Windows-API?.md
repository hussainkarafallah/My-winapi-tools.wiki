**API (Application Program Interface)** is a set of predefined Windows functions used to control the appearance and behavior of every Windows element (from the outlook of the desktop window to the allocation of memory for a new process). Every user action causes the execution of several or more API function telling Windows what's happened.

It is something like the native code of Windows. Other languages just act as a shell to provide an automated and easier way to access APIs. Whenever you perform any task in window, it gets executed by giving one or more calls to windows API. Say for example when you press a button on the form, windows sends a message to your windows procedure that eventually hidden from the user.

The windows API resides in the DLL's like User32.dll, GDI32.dll, Shell32.dll etc in the windows system directory. These basic win32 API's are splits into three different flavors, depending on code resides in them.

The separation is as follows

* **User32.dll**- handles user interface stuff 
* **Kernel32.dll** - file operations, memory management 
* **Gdi32.dll** - involved in graphical whatnots 

These three files are collectively known as the 'Win32 API'. Our tool performs some services which are totally based on windows API. 
