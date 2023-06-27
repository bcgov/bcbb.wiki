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

## Configure the search view

By default, the BC base build will come with a search view.  This view should contain what should be displayed in search results, along with any field that will be used as a facet.  If a particular facet field should not be displayed in the search results it can be hidden.

1. go to /admin/structure/views/view/site_search
2. Ensure that Excerpt is added as a field as this will be the except returned from search based on the keywords being used to search
3. Because of the way Views renders individual fields, if a single search item is to have further HTML structure, it is actually easier to hide all of the fields and then use a Custom text field to structure the results.  The default search view is structured this way and the Global: Custom text field is actually what is rendered in the view and it uses tokens of the fields {{ field_name }} above it to determine the final render.
4. If there are certain fields that are intended to be used as a facet source, they must be added as a field in this view as they will become the source of the facet when configuring facets further down
5. Note the Format settings where row classes are added
6. Note the Filter criteria Search: Fulltext search (this is the keyword filter) and note that it is exposed to the user
7. Note that the sort criteria is the Relevance.  If date is an important aspect of order, it is better to boost a date field in search and leave the View sort as Relevance.
8. Note the Header contains the Results summary

## Configure the facets

Once the search view as been completed, fields defined in that view can now be used as facets.

1. go to admin/config/search/facets
2. click add facet
3. choose the search view
4. choose the Field in that view to be used as a facet
5. give it a name
6. the widget should be list of links, ensure that “show the amount of results is selected”, 
7. if the facet will contain a large number of results, it can be limited by using the “Soft limit”
8. do not set the reset link as these will be controlled by the facet summary
9. if the facet is a hierarchical taxonomy vocabulary, and that hierarchy needs to be maintained, it must be built by selecting “Build hierarchy tree”
10. if there is a dependancy on another facet, choose “dependent facet” to configure which other facet controls the appearance of this one
11. if this is a date facet, choose “Date item processor” to ensure proper date functionality
12. if this is a taxonomy vocabulary, ensure that the “Transform entity ID to label” is selected, otherwise only the TIDs will be displayed
13. Under the “Operator” ensure it is set to AND. This is typical behaviour for facets to NARROW search results, rather than broaden search results.  Use cases will vary, but the majority of the time AND is the preferred operator.
14. click save
15. repeat for all additional facets
16. ensure that a facet summary is created and that the selected facets are included in the summary.  This is also where the facet reset is configured along with its label

## Configure the search page

There are many different ways the search page can be built in Drupal, however the tried and trued method is to use a custom panel page so that each of the individual blocks, facets, summaries, and other items can be easily placed and themed.

1. go to admin/structure/page_manager/manage/site_search/general
2. go to the search site content: https://dv21.openplus.ca/admin/structure/page_manager/manage/site_search/page_variant__site_search-panels_variant-0__content?js=nojs
3. add the search block exposed form
4. add the current search filters (Facet summary)
5. add the search view
6. add the facets on the right and order them
