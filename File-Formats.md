# Instance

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

Example:

```
i 6000 1250 5500 1 4614
i 6000 1250 5500 1 4615
d 12000 1500 7500 3 299493
i 10000 1500 9500 1 7352
i 10000 1500 9500 1 7353
d 12000 1500 9500 2 337737
```

# Solution

This file specifies how the order timbers are to be cut from the inventory timbers.

The file is a space delimited text file with 5 columns.

| column | description
|---|---|
1 | a for allocation<br> c for cut
2 | inventory id
3 | (a) order id<br> (b) L,W or H dimension orthogonal to cut<br> L is greatest dimension, H is least dimension
4 | (a) reserved <br> (b)location along orthogonal dimension
5 | (a) reserved <br> (b)location along H dimension

Example

```
a i222 o1
a i222 o1
a i222 o1
a i222 o1
c i222 H 1000 1000
c i222 L 2000 0
c i222 L 4000 0
c i222 L 2000 1000
```
