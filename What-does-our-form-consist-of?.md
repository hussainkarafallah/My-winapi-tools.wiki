![](https://scontent-arn2-1.xx.fbcdn.net/v/t1.15752-9/41186988_284139202409351_6045965272907513856_n.png?_nc_cat=0&oh=145110a5969a22dd688ef4bf35e826f3&oe=5C20525B)

The first part of this project is the HotkeyManager. It's a C# written class that you can use in any C# windows forms project. It communicates with the system and let you assign key combinations to any function that you have in your code (with very simple interface).

This form has a Keylogger attached to it. which records the letters that you are tapping on your keyboard (in the implementation it recognizes only alphabet letters (it can recognize other keys easily but i just disabled them)). It saves the series of keys you tapped in a text file on the desktop.

First you need to run the form.

**Press Ctrl S** for starting the keylogger (starting fresh record)

**Press Ctrl P** for pausing current record

**Press Ctrl R** for resuming current record

Another feature of this form is that I assigned a hotkey

**Ctrl + O**

that copies any selected text from any running application on windows to the upper text box and tells which application window it was copied from.

The first button sends a message to notepad and transfers this text to the notepad using winapi sendmessage which is a very powerful tool for windows applications communication.

The second button is just an example for transferring data to another windows forms application I made by myself and the executable of the second form is in repo. (Basically there is no big deal about the second form it's just to show how to transfer data between windows forms if you have another application written in C#). It's called receiver.exe




 