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

## flex-shrink:
* think like flex-grow, but the opposite

## flex-flow:
* combines the flex-direction and flex-wrap properties
* default value is flex-flow: row-nowrap;

## justify-content:
* justify-content: flex-start; -default- items are positioned toward the start of the flex-direction.
* :flex-end; items are positioned toward the end of the flex-direction.
* :center; items are centered
* :space-between; items are evenly distributed in the line; first item is on the start line, last item on the end line
* :space-around; items are evenly distributed in the line with equal space around them. Note that visually the spaces aren't equal, since all the items have equal space on both sides. The first item will have one unit of space against the container edge, but two units of space between the next item because that next item has its own spacing that applies. 
* :space-evenly; items are distributed so that the spacing between items is equal, as well as the space between the first item and the start line, and the last item and the end line.

## align-items:
* essentially the same as justify content, but vertical
* align-items: stretch; -default- stretch to fill the container (while respecting min and max widths)
* :flex-start; items are placed at the start of the cross axis
* :flex-end; items are placed at the end of the cross axis
* :center; items are centered in the cross-axis