# Clean
For each item on your shelf, its parent folder will be moved to the system recycle bin.

This action is commonly used for "Observed Folders". When an item is added to an observed folder, a shelf will be opened for it. You can just use the shelf like usual.

## Advantage
Unlike the default "Move To Trash" action, this action cleans the **entire parent folder** instead of just the items on the shelf.

## Protection
The item and its parent folder will not be cleaned unless its parent folder contains a `clean.gopher-drops-over` file.