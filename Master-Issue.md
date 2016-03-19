Oldest issue is always master, as long as either
- it is over the similarity threshold
- it referenced to by another issue that is over the similarity threshold
 1. either by link and ("_dupe_" or "_duplicate_")
 2. or by similarity

Think of it as a weighted directed graph were you're never able to walk an edge that is below the similarity threshold.

`Set N (nodes) = {d1, d2, d3, d4}`

`Set E (edges) = {
(d1 <-- 0.9 d2),
(d2 <-- 0.8 d3),
(d4 <-- 0.7 d3),
}`

d1 = created 2014.02.03

d2 = created 2014.04.12

d3 = created 2014.07.11

d4 = created 2014.06.26

If the similarity thereshold _t_ is 0.6, then d1 will become master of d1, d2 and d3 in set _N_. If _t_ is 0.75, then d1 will be master of only d1 and d2, and d4 will be master of d3.