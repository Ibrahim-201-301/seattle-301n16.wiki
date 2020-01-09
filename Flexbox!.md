# Flexbox Cheatsheet

## display: flex;
* Defines a flex container
* enables flex content for all children of that parent container

## order:
* values are integers (-2, -1, 0, 1, 2)
* default position is order: 0;
* value determines the position of the element in relation to its original position

## flex-direction: 
* flex-direction: row; -default- items display left to right
* :row-reverse; items display right to left
* :column; items display in order from top to bottom
* :column-reverse; items display from bottom to top

## flex-wrap:
* flex-wrap: nowrap; -default- all items on one line
* :wrap; items will wrap onto multiple lines, from top to bottom.
* :wrap-reverse; items will wrap onto multiple lines, from bottom to top.

## flex-grow: 
* values are integers (no negatives)
* allows items to expand
* if this property is set to flex-grow: 1; all items will have the same width
* if one element has a flex-grow value of 2, it will take up twice the space as items with a flex-grow value of 1