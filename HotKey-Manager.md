```
    class Hotkey : IEquatable<Hotkey>
    {
        readonly uint fsModifier, key;
        readonly int id;
        readonly IntPtr Hwnd;
    }
```

The hotkey class represent our hotkey. If we need to register the hotkey we need the following.

* fsModifer (ctrl,alt,shift,window...etc) and the normal key (the second part of combination)
* Each hotkey registered in the system has a unique ID
* Each hotkey registered in the system is associated with a window, because whenever a hotkey is pressed the system should post a message somewhere. Each working window has a message queue that it processes. In our form we associate all hotkeys with our form window so all messages posted there.

In the code the other part of class is just to make it storable in a dictionary. In the dictionary we keep the hotkeys registered with their tasks (delegates which are pointers to function that could be anywhere).

```
        Dictionary<Hotkey, Action> registeredHotkeys;

        public HotKeyManager()
        {
            registeredHotkeys = new Dictionary<Hotkey, Action>();
        }
```

Just dictionary with normal constructor for our manager.

The key part here is to import functions from windows api dll so we can interact with the system and register hotkeys.


```
        [DllImport("user32.dll")]
        private static extern bool RegisterHotKey(IntPtr hWnd, int id, uint fsModifiers, uint vk);
        [DllImport("user32.dll")]
        private static extern bool UnregisterHotKey(IntPtr hWnd, int id);
```

The first function registers hotkeys. parameters are (window associated, unique id, modifier, key code).
The second function unregisters hotkey. parameters are (window associated , id). (Note that the id should be the same we registered the hotkey with).


```
        public void registerHotkey(IntPtr Hwnd , uint fsModifier, uint key , Action A)
```
This is the first part of the interface that you will use. You provide the window pointer, modifier key, key code, and the delegate (pointer to function) (in c# the function name shall work). the signature however should be
You can associate the same hotkey with more than one function, just call this function every time you need to connect the hotkey to some function in your code

```
        void A(){
        }    
```

```
        public void unRegisterHotkey(IntPtr Hwnd, uint fsModifier, uint key, Action A)
```
It does the contrary of our first function, it disconnects your hotkey from one function A that you have previously connected it to (if it was connected to other functions nothing turns disconnected excepted for the passed function A).

```
        public void handleMessage(IntPtr Hwnd , ref Message m)
```
The last part of our class, which reacts to hotkey pressing. As I told before, when a hotkey activates the system posts a message to the window that should be processed in a special function (it's explained on another page). This "special function" should just forward our hotkey manager with the message and it will do the rest (call functions). Please check the (main form) source code for better understanding.