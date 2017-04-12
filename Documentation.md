## To Create a Block to Display Node Titles of a Queue

You'll need the Queue ID, which is easily extracted from the URL on the
queue administration page.

Create a new block, and insert the following PHP snippet into the block:
```php
   <?php print nodequeue_node_titles(QUEUEID); ?>
```
If you want this queue to be printed in the reverse order, you can tell it
to print backward:
```php
   <?php print nodequeue_node_titles(QUEUEID, '', true); ?>
```
The '' in the line above is an optional title field. Feel free to put
something here, but it's not terribly necessary in a block.

Programmatically displaying nodes from a Queue
---------------------------------------------------------

The following funcitons can be used to display nodes from a subqueue, based on their position.
For more customized displays of content from a queue, please use the Views module (http://drupal.org/project/views).
For the most up to date Nodequeue API information, see http://drupal.org/node/293117.
Programmatic Ways of Displaying Content from a Queue

Nodequeue provides several functions which simplify getting a loaded node object from the front, back or a random position in a queue. For more selecting or displaying content in a more specific or complicated way, the Views module is probably your best bet.


## To Create a Block to Display Node Titles of a Queue

You'll need the Queue ID, which is easily extracted from the URL on the queue administration page.

Create a new block, and insert the following PHP snippet into the block:
```php
  <?php print nodequeue_node_titles($subqueue_id); ?>
```

If you want this queue to be printed in the reverse order, you can tell it to print backward:
```php
  <?php print nodequeue_node_titles($subqueue_id, '', TRUE); ?>
```

The '' in the line above is an optional title field. Feel free to put something here, but it's not terribly necessary in a block.
