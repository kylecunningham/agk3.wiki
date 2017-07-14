# Dialog example
This is the dialog example for AGK3.

[Here](https://raw.githubusercontent.com/kylecunningham/agk3/master/examples/dialogs.py) is the raw file.

## Code
    #Dialogs.py

#imports

from AGK.misc import dialog

from AGK.mainframe import window


#main

w = window.window("dialog example")

w.show()

dialog.dialog("This is some text.")

