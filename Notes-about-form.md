```
private void Form1_Load(object sender, EventArgs e)
        {
            formWindow = FindWindow(null, "Form1");


            hotkeyManager = new HotKeyManager();

            keyLogger = new KeyLogger();

            registerOurHotkeys();
        }

        void registerOurHotkeys()
        {

            hotkeyManager.registerHotkey(formWindow, (uint)fsModifiers.Control, (uint)Keys.O, performCopy);

            hotkeyManager.registerHotkey(formWindow, (uint)fsModifiers.Control, (uint)Keys.S, keyLogger.start);

            hotkeyManager.registerHotkey(formWindow, (uint)fsModifiers.Control, (uint)Keys.P, keyLogger.pause);

            hotkeyManager.registerHotkey(formWindow, (uint)fsModifiers.Control, (uint)Keys.R, keyLogger.resume);


        }
```

We make a new instance of keylogger and hotkey manager as soon our window launches. This function represents a sample of how to use hotkey manager. we are linking functions like (perform copy) to ctrl+o and other functions (from the keylogger) to other hotkeys. Notice that we register all hotkeys to the form window so that all messages are posted to the form window.

```
        protected override void WndProc(ref Message m)
        {


            if (m.Msg == WM_HOTKEY)
            {
                hotkeyManager.handleMessage(formWindow, ref m);
            }
            else base.WndProc(ref m);


        }
```

This is the function responsible for processing all messages posted to the form window. we just check that it's the message corresponding to (hotkey pressed) "WM_HOTKEY". In case yes, we just pass the message along with the window to the hotkey manager. otherwise, we just call the base class (maybe it's another type of message the form should process).

```
       void performCopy()
        {
            grabbedText.Text = getSelectedText();
            appName.Text = GetCaptionOfActiveWindow();
            SetForegroundWindow(formWindow);

        }
        String getSelectedText()
        {
            string before = Clipboard.GetText();
            SendKeys.SendWait("^(c)");
            string ret = Clipboard.GetText();
            Clipboard.SetText(before);
            return ret;


        }
```
Here is the part responsible for copying text from running windows. the function perform copy subscribes to clicking ctrl+o. we get the selected text using SendKeys function. we command the window with selected text (foreground window) to click (ctrl + c) with sendwait function. so that the content copied to clipboard we forward it to the textbox and return the clipboard to its state.


Description for some functions we use:

```
public static extern IntPtr FindWindow(String sClassName, String sAppName);

static extern bool SetForegroundWindow(IntPtr hWnd);

static extern int GetWindowTextLength(IntPtr hWnd);

static extern IntPtr GetForegroundWindow();
```

Findwindow finds the pointer to the window (with matching class name and matching appname). We can search by only one of them and set the other to null.

SetForegroundWindow we pass a window pointer to this function and it will be brought to top.

GetForegroundWindow gets a pointer to the top window running

