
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
4. specify the fields you want indexed in search
   1. select the *Search index* display
   2. move fields you do not want indexed to the *Disabled* section.
   ![](./images/sc_search_select_search_index.png)
5. save

## Configure Database server

For search to work, a database server needs to be configured. By default, Drupal will create a default search DB. For small projects, you can leave this alone. For large projects, it is best to use an external search DB such as SOLR and connect your Drupal project to it.

> **Note**: If you start with a default Drupal DB server, then switch over to Solr, go to `/admin/config/search/search-api/index/default_index/processors`, look for processors with the comment **"It is recommended not to use this processor with the selected server."**, de-select them and save.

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

By default, the BC base build will come with a search view. This view should contain fields to be displayed in search results, along with any field to be used as a facet.  Hide a facet field if you do not want it to display in the search results.

### Configure the fields

1. Go to `/admin/structure/views/view/site_search`
2. Add that *Search:Excerpt* as a field.  The excerpt is displayed when people search for keywords.
   > **Note**:  Because of the way Views renders individual fields, if a single search item is to have further HTML structure, it is easier to hide all the fields and then use a Custom text field to structure the results. The default search view is structured this way and the *Global: Custom text field* is rendered in the view. The  *Global: Custom text field* uses tokens of the fields `{{ field_name }}` to determine the final render. This field can only render fields that appear before it. We recommend keeping at the bottom of the field list.
   > ![](images/sc_search_global_text_area_with_tokens.png)

3. If there are certain fields that are used as a facet source, add them as fields in this view. They are the required source of the facets you will configure.

### Filtering and sorting

1. The filter *Search: Fulltext search*  (the keyword filter) is exposed to the user
2. The sort criteria is the *Relevance*. If *date* is an important aspect of order, it is better to boost a date field in search settings and leave the view sort as relevance.
8. The *Header* contains the results summary that you see at the top of the search page

![](images/sc_search_view_settings.png)

## Configure the facets

Once the search view is complete, fields defined in that view can be used as facets.

### Add a facet

1. Go to `admin/config/search/facets`
2. Click *add facet*
3. Under *Facet source* choose *View site search, display block*
4. Choose the field in that view to be used as a facet
5. The value entered the *Name* field will display in the facets column on the search page.
6. Save

![](images/sc_facets_add_facet.png)

#### Configure the facet

Once you save a facet, the configuration page opens for the facet you just created.

1. The widget should be a list of links, ensure that *show the amount of results* is selected.
2. if the facet will contain a large number of results, limit it by using the *Soft limit* option
8. **Note**: do not set the reset link as these will be controlled by the facet summary
9. If the facet is a hierarchical taxonomy vocabulary, and that hierarchy needs to be maintained, select *Build hierarchy tree*
10. if there is a dependancy on another facet, choose *Dependent facet*  to configure which other facet controls the appearance of this one
11. Choose *Date item processor* for date facets to ensure proper date functionality
12. For taxonomy vocabulary facets, select *Transform entity ID to label* or only the TIDs will display
13. Set the “Operator” to `AND`. This is typical behaviour for facets to narrow search results. Use cases will vary, but most of the time `AND` is the preferred operator.
14. Save
15. go to `/admin/config/search/facets`and validate that you see the facet you created in the list
  ![](images/sc_facets_summary.png)

### Configure or delete existing facet

1. go to `admin/config/search/facets`
2. in the operations column, select `edit` or `delete`

## Configure the search results page

There are many ways to build a search page in Drupal. The default method used by the base-build is to use a custom panel page.  With this approach, each of the individual blocks, facets, summaries, and other items can easily be placed and themed.

1. Go to `admin/structure/page_manager/manage/site_search/general`
2. Under *Variants* on the left, click *Search site* to expand it and click on *Content*
3. *Exposed form: site_search-block_1* is enabled by default. This is the exposed filter from the view. If it is missing, or if you need to add a different search block:
   1. Select *Add block*
   2. Select the block you want to add, most likely in the *Views* section
   3. Select *add block*
4. *Current search filters* are available by default this is the facet summary. You can remove them, replace them or add another block.
5. Add the search results view. This is the view you previously configured. by default, it will be `views_block:site_search-block_1`
6. By default, the `bcbb_search` module includes the *Conent type* facet. Add facets you have created by:
   1. Select *Add block*
   2. Select the facet block you want to add, it will be in the *Facets* section
   3. Select *add block*
7. Select *Update and save* at the bottom of the page.

![](images/sc_search_display.png)

> **Note:** while you are working with the content section of the varant, you will see regions **Top**, **Left** and **Right**. These are the regions as displayed on the search results page. Moving blocks between regions will affect where they display on the search page.
