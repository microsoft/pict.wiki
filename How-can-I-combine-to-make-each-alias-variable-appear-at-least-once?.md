exam:
`
# PICT myModelInput.txt > myModelOutput.txt 
_x: 0, 1|2|3|4|5|6|7|8|9
_y: 0, 10, 20, 30

IF [_x] = 0 THEN [_y] = 0;
`

I get the output:
`
_x	_y
1	20
2	30
3	0
4	10
0	0
`
I want to see the aliases(5 to 9) of variables(_x) that don't show up.

