# GRID

## grid-column-start, grid-column-end, grid-row-start, grid-row-end:
* take integer values (i.e. grid-column-start: 2;)
* take span values (i.e. grid-column-end: span 2;)
* abbreviated (syntax->  grid-column: start / end;)
+ start / end (i.e. grid-column: 1 / 4;)
+ start / span (i.e. grid-row: 1 / span 3;)
* super shorthand (syntax-> grid-area: grid-row-start / grid-column-start / grid-row-end / grid-column-end;)
+ i.e. grid-area: 1 / 2 / 5 / 4;

## grid-template-columns, grid template rows:
* take percent values (i.e. grid-template columns: 20% 20% 20% 20% 20%; //produces 5 columns which each take up 20$ of the container)
* take px/em/fr values (i.e. grid-template-columns: 200px 200px 200px 200px 200px;)
+ fr = fractional unit, a percentage of the available space
* repeat (syntax -> repeat: # times to repeat, % to repeat)
+ i.e. (repeat: 5, 20%; //accomplishes the same as the first example)
