These notes provide a general outline of how to build [Django](https://www.djangoproject.com) apps and [Django CMS](https://www.django-cms.org) plugins, and explain more specific details of the apps and plugins developed for the [Legume Federation](http://legumefederation.lis.ncgr.org) site.

## Building a Django app
Our apps are loosely based on the **polls** app described in the [Django documentation](https://docs.djangoproject.com/en/1.11/). As all apps have different functionality, these notes will not dictate any actual code, but instead refer you to the relevant sections (&sect;) of the [PDF](https://media.readthedocs.org/pdf/django/1.11.x/django.pdf) that discuss the **polls** app.

The following assumes that you have already set up a Django project and its database, and are in its directory (in our case, **~/legfed-django-site**). (If not, look earlier in Chapter 2.) Suppose you want to create a **tools** app. The important steps are:

1. Create the app (&sect;2.3.3)

> env/bin/python manage.py startapp tools

This creates the **tools** subdirectory, including minimal skeletons of the files required for the app.

2. Create a view (&sect;2.3.4) by modifying tools/views.py, tools/urls.py, and legfedsite/urls.py

At this point, you should see the message text from tools/views.py at **&lt;your_URL&gt;/tools** .

3. Create a model (&sect;2.4.2) in tools/models.py. For example, define a **Tool** class.

4. Activate your model (&sect;2.4.3) by adding the **tools** app to the INSTALLED_APPS list in legfedsite/settings.py

5. Since you changed the app's model, build and run its migrations.
> env/bin/python manage.py makemigrations tools
<br>env/bin/python manage.py migrate

This updates the model in your database.

6. Register the app (&sect;2.4.5) in tools/admin.py

Now you should be able to create instances of your model at **&lt;your_URL&gt;/admin**, under **Tools**.

7. Create a template for your app's view,
> mkdir -p tools/templates/tools
<br>vi tools/templates/tools/index.html

and add your [Django template code](https://docs.djangoproject.com/en/1.11/ref/templates/) there. This displays (as HTML) the objects passed by your _index_ view, at **&lt;your_URL&gt;/tools** .

### Species Manager app

### Resource Manager app

### Announcements app

## Building a Django CMS plugin
While it is possible to handle content management through apps, in practice their directory structure can make it tricky to link to the correct page. For example, we would like the **DATA STORE** page to display our **Data Downloads** view. However, the latter is part of the **Resource Manager** app, and expects to be displayed at **&lt;your_URL&gt;/resource_mgr/data** . As the page slug (the part following **&lt;your_URL&gt;/**) may not contain special characters like the forward slash, a better solution is to embed the content in a CMS plugin and add this to the **DATA STORE** page.

Creating a plugin is similar to creating an app, in fact a plugin is a special kind of app. The following process is based on the [Django CMS integration](http://docs.django-cms.org/en/latest/introduction/integrating_applications.html) and [Plugin development](http://docs.django-cms.org/en/latest/introduction/plugins.html) tutorials, so read these first.

1. Create the plugin
> env/bin/python manage.py startapp tools_cms_integration

2. The next few steps add functionality to your plugin. First, modify tools_cms_integration/models.py to wrap your **Tool** model in a **ToolPluginModel**.

3. Next, create cms_plugins.py
> vi tools_cms_integration/cms_plugins.py

and add the code to wrap your **ToolPluginModel** in a **ToolPluginPublisher**. This functions similarly to an app view, passing objects to a template for display.

4. Finally, create its template
> mkdir -p tools_cms_integration/templates/tools_cms_integration
<br>vi -p tools_cms_integration/templates/tools_cms_integration/tools_plugin.html

As this is meant to display the same content as tools/templates/tools/index.html, its code should be similar but not identical. The app template includes content blocks that allow it to serve as a standalone page, while the plugin template is meant to be contained in a page. Later, we will describe how to share the common code without duplicating it.

5. Add your plugin to the INSTALLED_APPS list in legfedsite/settings.py

6. Build and run its migrations
> env/bin/python manage.py makemigrations tools_cms_integration
<br>env/bin/python manage.py migrate

Now you should be able to drop your **Tools** template into the **TOOLS** page.

### Placing common content in a shared template
Earlier we mentioned that the plugin template code (tools_cms_integration/templates/tools_cms_integration/tools_plugin.html) will likely duplicate that in the app template code (tools/templates/tools/index.html), as they share the same content. To avoid duplication, we can move the common code into a separate template.

Suppose the common code is an unordered list of **Tools**. We paste it into a new template (say tools/templates/tools/list.html), then replace it with the line
> {% include 'tools/list.html' %}

in each of the original templates.

### Announcements plugin

### Species plugin

### Data Downloads plugin

### Tours plugin
