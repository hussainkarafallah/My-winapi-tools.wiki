KeyLogger is a simple class with simple interface. This class creates a file on desktop that will record your key presses. it has some functions (start , pause , resume) to control your recording and a keyboard hook who is responsible for recording your moves. Our class has a function addletter that subscribes to the hook and gets the feedback from it and you can do whatever you want by modifying this function (instead of writing to file).

Now let's move to the important part Keyboard hook:

This class as well is based on windows api.
```
        static extern IntPtr SetWindowsHookEx(int idHook, keyboardEventHandler callback, IntPtr hInstance, uint theardID);
```
 * **idHook** : it refers to the type of hook your are initializing for ex you can monitor (keyboard messages,mouse messages,keyboard low level, messages system send to I/O .. etc). There is a whole list you can find at msdn (each with its corresponding code).
 * **callback** : a pointer to the function that will subscribe to the keyboard events (in our case it's catcher). it must have the same signature as a keyboard event as they are specified in c#
 * **hinstance** : a pointer to the library this function exist (callback) if it's written in the code we can set it to 0
 * **threadId** : the thread we want to run our hook on, in case it's 0 then it runs on all threads

```
        public struct keyBoardHookStruct
        {
            public int vkCode;
            public int scanCode;
            public int flags;
            public int time;
            public int dwExtraInfo;
        }
```

This struct presents the data the monitor will send to our function to process the keyboard event. we care only about the vk code.

```
        public int catcher(int Code, int wParam, ref keyBoardHookStruct lParam)
```

This function is the subscriber for the low level keyboard events. each event will be handled in this function. the state of the stroke is stored in wParam. some other details about the event are in lParam (timing,keypressed...etc).

We have 2 events keyDown , keyUp . we can subscribe to them in the keylogger class and for any of these events we can do whatever we want (record keys pressed up, .. etc). 

In the keyboard logger class , the function add letter subscribes to the event keyDown so we write each key pressed down to our file.