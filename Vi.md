## Basic functionality

vi (pronounced vee eye) is a text editor that you can use to create and modify character files.

To create a new file named main.cpp in your current directory, run the following command.

~~~
vi main.cpp
~~~

__changing modes__

When you start vi as above, you are in command mode.
Press _i_ to leave command mode and enter insert mode.
You can now insert text into the file.
After entering text, press the escape key to leave insert mode and return to command mode.

__saving__

Changes to file contents that you see in the editor are not automatically saved into the file system.
To save changes, open the vi command prompt by entering a colon.
The colon appears at the bottom of the window with the cursor.
Keyboard input will now appear after the colon.
To save, enter a _w_ at the command prompt (press the w key and then the enter key).

__quitting__

To quit vi, enter `:q`.

__saving and quitting__

To save and quit, enter `:wq`.

The following table summarizes the basic functionality covered to this point.

| command |   description    | example   | result                                      |
|---------|------------------|-----------|---------------------------------------------|
| i       | insert | x<br>3x   | deletes 1 character<br>deletes 3 characters |
| &lt;esc>| escape | esc | returns to command mode if you are in insert mode |
| :w      | write  | :w | writes changes to file system |
| :q      | quit   | :q | quits vi if there are no pending changes |
| :wq     | write and quit | :wq | writes changes to file system and quits vi |

You now have all you need to create and edit files using vi.
However, you may want to make use of additional functionality,
which you can get by searching the internet.
The remainder of this page includes additional functionality that I commonly use.

## Additional functionality

| command |   description    | example   | result                                      |
|---------|------------------|-----------|---------------------------------------------|
| x       | delete character | x<br>3x   | cuts 1 character into memory<br>cuts 3 characters into memory |
| d&lt;space>| delete character | d<space>  | same as x command |
| dw      | delete word      | dw<br>2dw | cuts 1 word into memory<br>cuts 2 words into memory           |
| dd      | delete line | dd<br>4dd | cuts one line into memory<br>cuts 4 lines into memory |
| y<space>| yank character | y<space>  | copies 1 character into memory |
| yw      | yank word      | yw<br>2yw | copies 1 word into memory<br>copies 2 words into memory           |
| yy      | yank line | yy<br>4yy | copies one line into memory<br>copies 4 lines into memory |
| p       | paste from memory | p | pastes from memory |
| u       | undo             | u<br>4u   | undo previous action<br>undo previous 4 actions  |
| 0       | go to start of line | 0 | goes to start of line |
| $       | go to end of line | $ | goes to end of line |
| b       | go to beginning of word | b| goes to start of word |
| e       | go to end of word | e | goes to end of word |
| ~       | toggle case | ~ | toggles the case of a letter character |
| o       | open new line below | o | inserts new line after current line and enters insert mode |
| O       | open new line above | O | inserts new line above current line and enters insert mode |
| a       | add characters      | a | enters into insert mode after current character |
| A       | add characters at end of line | A | enters into insert mode at the end of the line |
| !q      | discard changes and quit | !q | quits without saving changes to file system |
| :e      | edit a different file | :e sam.cpp | if there are no pending changes, opens _sam.cpp_ in editor |
| :e#     | edit previous file | :e# | if you used `:e` to open a different file, returns to the previous file |
| v       | visual mode | v | enters into visual mode to highlight text; follow by `y` to copy or `x` to cut |
