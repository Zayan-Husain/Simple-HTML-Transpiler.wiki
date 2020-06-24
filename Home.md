# Simple HTML Transpiler Documentation
Create a website without knowing HTML and CSS.
_Easier than the English Language._

Here is how to create a:

## Image
To create an image, you write the url in double quotes ("") and then write the word `IMG`.

An example is:

`" https://your_website.com/your_image.png" IMG PRINTHTML`

If you want a placeholder image, just put: `IMG PRINTHTML` and you will get a kitten placeholder.

## Hello, World
To create a basic page example (to write "Hello, World" on a page), you just need to write this:

`" Hello, World" title1 PRINTHTML`

and you have a big title of "Hello, World!".

## 3 Column layout
To create a 3 column layout you only need to write: 

`ROW 12 4 COL " column 1" p
12 4 COL " column 2" p
12 4 COL " column 3" p PRINTHTML`

## Samples
In the github page (https://github.com/Zayan-Husain/Scripting-Language), In the "code" directory, you will see a folder called "samples". Click that and you will see multiple ".txt" files. Their names are self-explanatory.

## Export as .zip compressed folder
If you want, you can export the code as a zip folder.
To use it, just use the

`SaveAs`

command instead of `PrintHtml`.