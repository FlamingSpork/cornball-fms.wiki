Cornball does not automatically generate event schedules, unlike the actual FMS.  The user must use a text editor or spreadsheet program that supports CSV formatting.

`Match Number,Red,Blue,Yellow,Green,Type`  This line is added for readability in a spreadsheet application.

`1,3003,1511,340,20,Practice`  [Match Number],[Team1],[Team2],[Team3],[Team4],[Match Type]

The match types are:
* Practice
* Qualification
* Elimination
* Final

The numbers of the match types in the [.event](.event) file must be accurate, or the program will segfault.  Use of semicolons instead of commas will also cause a segfault.

If you don't know the team numbers for the elimination and final matches yet, you can put zeros, then run through the other matches, then save and exit Cornball.  You can then open schedule.csv and insert the correct numbers, and then relaunch Cornball.  After relaunching, you will need to key the scores in to the `Correct Scores` form.

An example of a schedule file can be found [here](https://github.com/FlamingSpork/cornball-fms/blob/master/schedule.csv).

Example:
![](http://c1.staticflickr.com/1/379/19496563625_e9ef45af42_b.jpg)