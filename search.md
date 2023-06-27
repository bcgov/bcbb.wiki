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
   ![](./images/sc_manage_display.png)
3. Scroll to the bottom of the page
   1. expand *Custom display settings*
   2. select *Search index*, 3. click *save*.
![](./images/sc_search_add_search_display.png)
4. Specicify the fields you want indexed in search
   1. select the *Search index* display
   2. move fields you do not want indexed to the *Disabled* section.
   ![](./images/sc_search_select_search_index.png)
5. save

## Configure Database server

For search to work, a database server needs to be configured. By default, Drupal will create default search DB. For small projects, you can leave this alone. For large projects it is best to use an external search DB such as SOLR and connect your Drupal project to it.

> **Note**: If you start with a default Drupal DB server, then switch over to Solr, go to `/admin/config/search/search-api/index/default_index/processors`, look for prcessors with the comment **"It is recommended not to use this processor with the selected server."**, de-select them and save.

## Configure search

### Manage the content index

1. Go to `/admin/config/search/search-api/index/default_index/edit`
2. Under *Datasources* choose the source you want to index, usually this will be *Content*
3. Under *Configure the content datasource*, choose the bundle you want to index. This will be a list of content types.
    >**Note**, If you have additional datasources, you will have the option to configure them here. For example, if you chose *Taxonomy term* as a datasource, you will see *Configure the taxonomy term datasource*.
4. save

### Manage the search fields

Manage the search fields at `/admin/config/search/search-api/index/default_index/fields`

#### General

1. In the *General* section, click *edit* in the operations column
2. Select the user role to be used in the rendering of the HTML. The most common is *Anonymous user* which would render the HTML as if it were being viewed by the anonymous user.
3. In *View mode* select *Search index*. This is the view mode you created earlier and contains the fields you want indexed.
4. Do this for each of your content sources
5. save

![](./images/sc_manage_search_fields_general.png)
