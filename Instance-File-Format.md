This file specifies the inventory timbers, and the demand timbers to be cut from the inventory.

The file is a space delimited text file with 6 columns.  The lines can be in any order.

| Column | Description
|---|---|
1 | i for inventory<br> d for order demand
2 | Length of timber
3 | Width of timber
4 | Height of timber
5 | Count of timbers with this dimension
6 | ID of timber<br> string with no spaces

The dimensions can be at any scale and in any units, so long as every line uses the same scale and units.

Although columns 2,3,4 are labelled L,W,H the dimensions may be entered in any order.

It is OK to have several lines with the same contents.
