
Q2. Explain the role of the following key properties in the Flexbox layout model.

1. justify-content – Main-axis alignment
Role: Controls how flex items are spaced horizontally (in a row) or vertically (in a column), along the main axis.

Common values:
flex-start → items start at the beginning
flex-end → items at the end
center → items in the center
space-between → equal space between items
space-around → equal space around items
space-evenly → equal spacing between and outside items

2. align-items – Cross-axis alignment
Role: Aligns items along the cross axis (perpendicular to the main axis).

Common values:
flex-start → align to the top (or left in column mode)
flex-end → align to the bottom (or right in column mode)
center → align to the center
stretch → stretch items to fill cross-axis (default)
baseline → align text baselines

3. gap – Space between items
Role: Adds consistent spacing between flex items without needing margins.

Works in both axes and can be:
gap: 10px; → uniform spacing
row-gap: 10px; column-gap: 20px; → different spacing for rows/columns.

4. flex-direction – Main-axis direction
Role: Defines the direction of the main axis (and the order of items).

Values:
row (default) → items in a row, left to right
row-reverse → items in a row, right to left
column → items in a column, top to bottom
column-reverse → items in a column, bottom to top

5. flex-wrap – Multi-line handling
Role: Determines if items stay on one line or wrap to multiple lines.

Values:
nowrap (default) → all items on one line
wrap → items wrap to the next line if needed
wrap-reverse → items wrap in reverse order
