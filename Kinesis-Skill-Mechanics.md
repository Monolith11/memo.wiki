# Law of Gravity
Base attack interval 3600  
Attack interval lower cap 1200  
Substract by 810 each max pulled count  
1st gravity hit occurs at 1500ms from start regardless of attack interval.

Time | Condition | Current interval
--- | --- | ---
0 | first hit | 3600
1500 | 1st gravity hit | 2790
4290 | 2nd gravity hit | 1980
6270 | 3rd gravity hit | 1200
7470 | 4th gravity hit | 1200
8670 | 5th gravity hit | 1200

Gravity hit is increasing final damage per hit and capped at +40%  
Seems +15% each max pulled count. (maybe)