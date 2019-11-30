These notes provide a general outline of how to build [Django](https://www.djangoproject.com) apps and [Django CMS](https://www.django-cms.org) plugins, and explain more specific details of the apps and plugins developed for the [Legume Federation](http://legumefederation.lis.ncgr.org) site.

## Building a Django app
Our apps are loosely based on the **polls** app described in the [Django documentation](https://docs.djangoproject.com/en/1.11/). As all apps have different functionality, these notes will not dictate any actual code, but instead refer you to the relevant sections (&sect;) of the [PDF](https://media.readthedocs.org/pdf/django/1.11.x/django.pdf) that discuss the **polls** app.

The following assumes that you have already set up a Django project and its database, and are in its directory (in our case, **~/legfed-django-site**). (If not, look earlier in Chapter 2.) Suppose you want to create a **widgets** app. The important steps are:

1. Create the app (&sect;2.3.3)

> env/bin/python manage.py startapp widgets

This creates the **widgets** subdirectory, including minimal skeletons of the files required for the app.

2. Create a view (&sect;2.3.4) by modifying widgets/views.py, widgets/urls.py, and legfedsite/urls.py

At this point, you should see the message text from widgets/views.py at **\<your_URL\>/widgets** .

3. Create a model (&sect;2.4.2) in widgets/models.py. For example, define a **Widget** class.

4. Activate your model (&sect;2.4.3) by adding the **widgets** app to the INSTALLED_APPS list in legfedsite/settings.py

5. Since you changed the app's model, build and run its migrations.
> env/bin/python manage.py makemigrations widgets
<br>env/bin/python manage.py migrate

This updates the model in your database.

6. Register the app (&sect;2.4.5) in widgets/admin.py

Now you should be able to create instances of your model at **\<your_URL\>/admin**, under **Widgets**.

7. Create a template for your app's view,
> mkdir -p widgets/templates/widgets
<br>vi widgets/templates/widgets/index.html

and add your [Django template code](https://docs.djangoproject.com/en/1.11/ref/templates/) there. This displays (as HTML) the objects passed by your index view, at **\<your_URL\>/widgets** .

## Our apps

A Resource may contain multiple Species, and the Species view lists associated Resources. Therefore, note that the Resource Manager and Species Manager depend on each other.

### Species Manager app
**species_mgr/**
- **apps.py**: Defines verbose_name to display on the admin page as **Species Manager** instead of **species_mgr**.

- **models.py**:
  1. verbose_name_plural prevents the admin page from prompting users to edit **Speciess**.
  2. get_abbreviation() uses the **abbreviation** field if entered, otherwise it constructs the 'Gensp' text.
  3. **icon** is a FilerImageField, which lets the user choose from existing species icons.

- **views.py**: The object sent to the template is a zipped table with Species objects in column 0 and their associated Resources in column 1.

- **templates/species_mgr/**
  - **index.html**: Standalone Species page (not normally visible).
  - **species-table.html**: Shared template defining the HTML table of Species and their associated Resources. The second column displays the species name and an unordered list of its Resources, grouped by Organization using the 'regroup' template (&sect;6.20.2, pp. 1339-1341) so as to appear on a single line. The first column contains the species icon, cropped to 100 &times; 100 pixels and either top-aligned (with a long Resource list) or centered vertically (with a short one).

### Resource Manager app
**resource_mgr/**
- **admin.py**: The DataDownloadAdmin, TourAdmin, and ToolAdmin classes tell Django CMS to hide the Species selector in their user interface.

- **apps.py**: Defines verbose_name to display on the admin page as **Resource Manager** instead of **resource_mgr**.

- **models.py**:
  1. An Organization has a name, and optionally a URL, contact e-mail, and icon (for its logo). For now, these are CharFields, though Django does provide a URLField and EmailField that automatically validate the content. Note that using a CharField allows quasi-obfuscated e-mail addresses like **\<user\> AT \<organization\> DOT org**.
  2. A Resource has a unique Organization and multiple Species (but possibly none).
  3. Resources must be ordered first by **org**, in order to group them by organization in the Species template.
  4. get_text() returns **text** if entered, otherwise it uses the Organization name.
  5. \_\_str\_\_() appends to get_text() the list of species abbreviations. This gives each Resource a unique identification string on the admin page.
  6. DataDownload and Tour are now subclasses of Resource. Their Species is set to None, and hidden in the user interface.
  7. Tool is another subclass of Resource. It represents a URL where you can input data and perform an analysis that creates new data. Therefore, it includes an input data type, output data type, and analysis type. It is ordered first by analysis type, in order to group Tools by that field. Its Species is set to None, and hidden in the user interface.

- **views.py**: For Tools, we send two objects to the template. tools_list is a simple list of Tools, but tools_graph_json (in progress) contains layout information for the Tools graph.

- **templates/resource_mgr/**
  - **index.html**: For completeness, this just posts a message that there is no page that displays a list of all Resources, instead different types of Resources appear on different pages.
  - **data.html**: Standalone Data Store page, not normally visible.
  - **data-downloads.html**: Shared template with an unordered list of Data Downloads.
  - **gwas.html**: Standalone form for registering GWAS metadata. It uses regular HTML inputs and Ajax calls rather than the Django framework, and saves the metadata to files instead of to the project database. For now, only data.html includes it.
  - **organizations.html**: Shared template with an unordered list of Organizations.
  - **tours.html**: Standalone Tours page, not normally visible.
  - **tours-list.html**: Shared template with an unordered list of Tours.
  - **tools.html**: Standalone Tools page, not normally visible.
  - **tools-list.html**: Shared template with an unordered list of Tools organized by analysis type, and some tentative D3.js code that displays a graph whose nodes are input and output data types, and whose edges are the Tools (= analysis types). (**To do**: improve the layout.)

### Announcements app
**announcements/**
- **models.py**: clean() throws a ValidationError if start_date > end_date.

- **views.py**: The queries compare to today's date to return lists of upcoming and past Announcements.

- **templates/announcements/**
  - **index.html**: Standalone Announcements page, not normally visible.
  - **list.html**: Shared template with an unordered list of upcoming Announcements and a link to the Past Meetings page. The text depends on each Announcement's date range, to avoid repeating a common date, month, or year.
  - **past.html**: Standalone Past Meetings page. Its format is similar to that of list.html, but in reverse order to display more recent meetings on top.

### Linkout Manager app
**linkout_mgr/**
- **models.py**:
  1. A **linkout** is essentially a URL that returns a list of relevant links. A **true linkout** returns links stored at another site, while a **pseudo-linkout** creates links on the fly.
  2. The URL is created by using a regular expression to capture fields from a search string supplied by the end user, then inserting these into a URL format.
  3. clean() throws a ValidationError unless the URL format and regular expression contain at least one field placeholder. **To do**: make sure that the regular expression captures enough fields to fill the URL format.
  4. The base class is LinkoutService, its subclasses (so far) are GeneLinkout and GenomicRegionLinkout. A GeneLinkout takes the gene name as its search string, while a GenomicRegionLinkout takes a sequence (_e.g._ chromosome) name as its search string. It also requires the region's start and end positions (in bp).

- **views.py**:  There are three views.
  1. index: This view calls the model's service.get_linkouts() to construct an aggregated list of links, and passes this to the template.
  2. service: Web service view that returns aggregated linkouts in the same JSON format as the true linkouts, accessible by AJAX.
  3. test: Performs automated testing of registered linkout services.

- **templates/linkout_mgr/index.html**: Displays a list of links returned from the user's query for a gene or genomic region.
- **templates/linkout_mgr/test.html**: Test page for linkout services.

### InterMine Manager app
**intermine_mgr/**
- **models.py**: [InterMine](http://intermine.org) is an open source biological data warehouse. Each mine has a name and URL.

- **views.py**: There are three views.
  1. index: Aggregates keyword search results from available InterMines, optionally filtered by facets (category, mine, organism). The code makes one pass to extract the facet information and result count (total_hits), then a second pass to sort the aggregated results by relevance score. Returns up to 100 results per page.
    - category2identifiers: dictionary of expected result fields for each category.
    - sequence_categories: categories expected to have a sequence length field (but currently do not!).
    - value_list_paths: categories that require a menu of existing values (as opposed to arbitrary text input) in a template constraint.
    - value_list_name_paths: organism name can be Any as well.
  2. templates: Returns a list of available templates (predefined queries) for each mine.
  3. template_constraints: Returns the list of constraints (query WHERE clauses) for the selected template, and the corresponding results.

- **templates/intermine_mgr/index.html**: Displays the InterMine Search page and results, filterable by facet.
- **templates/intermine_mgr/templates.html**: Displays the list of available templates for each mine. The user may now login to access user-based templates and lists.
- **templates/intermine_mgr/template_constraints.html**: Posts the constraint form fields for the selected template, and displays the results.

### Other code
- **legfedsite/templatetags/filters.py**: Various useful custom filter definitions for extracting data passed to a Django template. ([Documentation](https://docs.djangoproject.com/en/1.11/howto/custom-template-tags/))

## Building a Django CMS plugin
While it is possible to handle content management through apps, in practice their directory structure can make it tricky to link to the correct page. For example, we would like the **DATA STORE** page to display our **Data Downloads** view. However, the latter is part of the **Resource Manager** app, and expects to be displayed at **\<your_URL\>/resource_mgr/data** . As the page slug (the part following **\<your_URL\>/**) may not contain special characters like the forward slash, a better solution is to embed the content in a CMS plugin and add this to the **DATA STORE** page.

Creating a plugin is similar to creating an app, in fact a plugin is a special kind of app. The following process is based on the [Django CMS integration](http://docs.django-cms.org/en/latest/introduction/integrating_applications.html) and [Plugin development](http://docs.django-cms.org/en/latest/introduction/plugins.html) tutorials, so read these first.

1. Create the plugin
> env/bin/python manage.py startapp widgets_cms_integration

2. The next few steps add functionality to your plugin. First, modify widgets_cms_integration/models.py to wrap your **Widget** model in a **WidgetPluginModel**.

3. Next, create cms_plugins.py
> vi widgets_cms_integration/cms_plugins.py

and add the code to wrap your **WidgetPluginModel** in a **WidgetPluginPublisher**. This functions similarly to an app view, passing objects to a template for display.

4. Finally, create its template
> mkdir -p widgets_cms_integration/templates/widgets_cms_integration
<br>vi widgets_cms_integration/templates/widgets_cms_integration/widgets_plugin.html

As this is meant to display the same content as widgets/templates/widgets/index.html, its code should be similar but not identical. The app template includes content blocks that allow it to serve as a standalone page, while the plugin template is meant to be contained in a page. Later, we will describe how to share the common code without duplicating it.

5. Add your plugin to the INSTALLED_APPS list in legfedsite/settings.py

6. Build and run its migrations
> env/bin/python manage.py makemigrations widgets_cms_integration
<br>env/bin/python manage.py migrate

Now you should be able to drop your **Widgets** template into the **WIDGETS** page.

### Placing common content in a shared template
Earlier we mentioned that the plugin template code (widgets_cms_integration/templates/widgets_cms_integration/widgets_plugin.html) will likely duplicate that in the app template code (widgets/templates/widgets/index.html), as they share the same content. To avoid duplication, we can move the common code into a separate template.

Suppose the common code is an unordered list of **Widgets**. We paste it into a new template (say widgets/templates/widgets/list.html), then replace it with the line
> {% include 'widgets/list.html' %}

in each of the original templates.

## Our plugins

For each plugin, **models.py** duplicates a query, and **cms_plugins.py** duplicates a list of objects, from the corresponding app's **views.py**. &rarr; Deduplicate the code, if possible.

### Announcements plugin
**announcements_cms_integration/**
- **templates/announcements_cms_integration/announcement_plugin.html**: Uses the **list** shared template from the Announcements app.

### Species plugin
**species_cms_integration/**
- **templates/species_cms_integration/species_plugin.html**: Uses the **species-table** shared template from the Species Manager app.

### Data Downloads plugin
**resources_cms_integration/**
- **templates/resources_cms_integration/data_downloads_plugin.html**: Uses the **data-downloads** shared template from the Resource Manager app.

### Tours plugin
**resources_cms_integration/**
- **templates/resources_cms_integration/tours_plugin.html**: Uses the **tours-list** shared template from the Resource Manager app.

### Tools plugin
**resources_cms_integration/**
- **templates/resources_cms_integration/tools_plugin.html**: Uses the **tools-list** shared template from the Resource Manager app.
