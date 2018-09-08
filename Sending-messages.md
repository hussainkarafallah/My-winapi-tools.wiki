Sending messages is a very powerful tool in windows api. If you know the skeleton of some windows application you can almost command it to do anything you want. If you have written a c# application you can easily 

```
 private void button1_Click(object sender, EventArgs e)
        {
            Process pr = new Process();
            ProcessStartInfo prs = new ProcessStartInfo();
            prs.FileName = @"notepad.exe";
            pr.StartInfo = prs;
            pr.Start();

            Thread.Sleep(100);

            IntPtr notepadTextbox = FindWindowEx(pr.MainWindowHandle, IntPtr.Zero, "Edit", null);

            SetForegroundWindow(pr.MainWindowHandle);

            SendMessage(notepadTextbox, WM_SETTEXT, 0, "Text copied from box \n \n " + grabbedText.Text);
        }
```

For example this function triggers when clicking the first button in the form. it opens the text copied from some application in a notepad process.
What happens is that we first launch a notepad process and get this process id and of course the pointer to this notepad window.

we use function findWindowEx to get a pointer to the "edit box" child of the notepad that we will send the message to command it to set its contents to the string.
```
        public static extern int SendMessage(IntPtr hWnd, int uMsg, int wParam, string lParam);
```

hWnd represents the window we are messaging

uMsg represents the type of the message we are sending (check the list in microsoft docs).

the other 2 parameters are data passed along with the message and it differs from message to message (for each type of message these parameters differ).

The last part i discussed is sending data to another application. For that i just implemented a simple form called receiver just to try this data transfer

