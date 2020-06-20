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

To create uneven columns, it's basically the same thing.

`ROW 12 6 COL " column 1" p
12 2 COL " column 2"
12 4 COL " column 3"`

If the sum of all column sizes is more than 12, the last column(s) would go to the next line.

`ROW 12 9 COL " column 1" p
12 6 COL " column 2 (on the next line)" p`

6 + 9 > 12, so the last column goes to the next line.

In the next example, there will be 3 columns that go to the next line.

`ROW 12 10 COL " column 1" p
12 10 COL " column 2 (on the next line)" p
12 10 COL " column 3 (on the next NEXT line)" p
12 6 COL " column 4 (on the last line, finishes last line)" p PRINTHTML`