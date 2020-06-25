# How to Use: 

To write code, you can go to your favorite text editor (or just Notepad) and write code there.
Then, you can go to 

https://zayan-husain.github.io/Scripting-Language/

and paste the code in the text box.
Then, you click the button "Submit" and see results at the bottom.

## Simple "Hello, World!"

For example, you can write:

`" Hello, World!" p PRINTHTML`

and paste it in the text box, and it will print the results at the bottom (you may have to scroll down).

## How to show work

But, to show the results on the screen, you will have to use `PRINTHTML` it isn't at the end already.

## How to save work

To save your work in a zip folder, instead of PRINTHTML, write SAVEAS.

## Arguments

Some words have arguments, like rows, columns, paragraphs, etc.
Arguments are somethings we write to pass data to words.
Arguments come **before** words.
For example, columns have two arguments, column width on large screens, and column width on small screens.
It would look like this.

`12 6 COL`

12 means that the column would be the size of 12 columns on **small** screens. 6 means the column would be the size of 6 columns (half a row) on **large** screens.
6 would be the first argument, and 12 would be the second argument (from the right).
Sometimes words have a third optional argument for **classes** (see https://github.com/Zayan-Husain/Simple-HTML-Transpiler/wiki/Classes).