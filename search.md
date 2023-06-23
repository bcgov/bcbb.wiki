include:

installation
config search api
config facets
config search results view mode
config search results view (just a mention this is where to do it, now how to use views)
config search page layout

## Introduction

The search module included in the base-build is a custom module that includes dependencies and modules to get you up and running with search.

## Assumptions

1. You have installed Drupal using the BC base-build.
2. You are logged in with an account that has administrative access to the site.

## Installation

1. go to `/admin/modules`
2. in the search box, search for `bcbb_search`
3. check the box to the left of `bcbb_search`
4. Scroll to the bottom of the page
5. click *Install*

> **TIP**: If you have access to the command line, you can install by typing `drush en bcbb_search` from the directory containing your project

## Configure the search display mode

On a content type, there is a display mode available to store the fields you want indexed in a search.

1. Go to `/admin/structure/types/manage/my_content_type`
2. Click the tab that says *Manage display*
   ![](./images/sc01_manage_display.png)
3. Scroll to the bottom of the page, 1. expand *Custom display settings*, 2. select *Search index*, 3. click *save*. This makes the display mode available to work with.
   ![](./images/sc01_add_search_display.png)
