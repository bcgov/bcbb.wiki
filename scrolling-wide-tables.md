## Why we need this feature

Some data tables are very wide and scroll off the side of the page.

Bootstrap 5 comes with class called `table-responsive` that will add a sideways scroll to wide tables. This works, however, there are some disadvantages:

1. It is not always obvious to users that there is more content off screen.
2. Not all browsers show a scrollbar.
3. Not all input devices will allow you to swipe left or right to scroll the table.
4. It there is a scrollbar, it is often at the bottom of the table, so you cannot scroll and see content at the top of the table at the same time.

## What this feature does

Javascript looks for tables wrapped in the class `table-responsive` then detects if the table fits in the viewport or not. If some of the table is off to the side, the code adds buttons the full height of the table to the side. A button will only show if there is offscreen content.

![screenshot showing the scroll button on a table](/images/scrolling-table-button.png)

## How to use it

1. Attach the library to the theme  

  ```yml
  libraries:
    - bcbb_other/bcbb-scroll-tables
  ```

2. wrap the table in a block-level element with a class `table-responsive`.

>[!TIP]
>This feature works best with tables that have a lot of data. For smaller tables, consider a table that collapses on mobile. The best solution is to only use tables when there is no other reasonable way to make the content understandable.
