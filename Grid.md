# How to use the CSS grid in Simple HTML Transpiler

The grid is a set of columns and rows. The number of columns in each row in our grid is 12.
6 columns, for example, is half of the grid. To have a 2 column layout, you need to columns each the size of 6 columns of the grid.
For example, to create a 2 column layout, you can do this.

`ROW 12 6 COL " column 1" p
12 6 COL " column 2" p PRINTHTML`

`12 6 COL` means a column with the size of 6 colums on large screens, and the size of 12 colums (the size of the grid) on smaller screens.

To create a 4 column layout, you do:

`ROW 12 3 COL " column 1" p
12 3 COL " column 2" p
12 3 COL " column 3" p
12 3 COL " column 4" p PRINTHTML`