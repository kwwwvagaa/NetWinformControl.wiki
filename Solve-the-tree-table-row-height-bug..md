Because the tree table needs to calculate the height of the parent and change it, you need to turn off the automatic calculation of the height. The table control has the property IsCloseAutoHeight, the role of this property is 
# whether to automatically adjust the maximum height (when true, you need to manually calculate the height, please use with caution)

When the RowType property of the table control is UCDataGridViewTreeRow, IsCloseAutoHeight is automatically changed to True, and you do not need to manually modify it again.

When you customize the tree row control, you need to manually specify IsCloseAutoHeight=true.