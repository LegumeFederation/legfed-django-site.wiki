The [Legume Federation](http://legumefederation.lis.ncgr.org) site displays structured content through a [Django](https://www.djangoproject.com) [CMS](https://www.django-cms.org) interface. As a content manager with administrative access, you will enter information through a convenient form rather than directly editing HTML pages.

### How do I add a Species icon?
1. Obtain an image file for your species, for example by downloading a public domain image from [Wikipedia](https://en.wikipedia.org/wiki/Main_Page). So far, we have observed the filename convention _Genus_species.jpg_, but this is not strictly necessary.
2. On the [Site Administration](http://legumefederation.lis.ncgr.org/admin/) page, scroll down to FILER and click on **Folders**.
3. Click the **species icons** folder.
4. Check that no icon already exists for your species. Click the **Upload Files** button. Select and upload your image file.

### How do I add a Species?
1. On the [Site Administration](http://legumefederation.lis.ncgr.org/admin/) page, scroll down to SPECIES MANAGER and click on **Species**.
2. Check that your species does not already exist. Click the ADD SPECIES button.
3. Enter its genus, species, and common name(s).
4. If desired, override its default abbreviation (_Gensp_).
5. Click the **Choose File** button to add its icon.
6. Finally, click SAVE.

### How do I add an Organization?
1. On the [Site Administration](http://legumefederation.lis.ncgr.org/admin/) page, scroll down to RESOURCE MANAGER and click on **Organizations**.
2. Check that your organization does not already exist. Click the ADD ORGANIZATION button.
3. Enter its name.
4. Optionally add a URL, contact e-mail, and icon (similar to the instructions above for species icons, except these are under **Organization icons**).
5. Finally, click SAVE.

### How do I add a Resource?
1. On the [Site Administration](http://legumefederation.lis.ncgr.org/admin/) page, scroll down to RESOURCE MANAGER and click on **Resources**.
2. Check that your resource does not already exist. Click the ADD RESOURCE button.
3. From the list of existing organizations, select the one that provides this resource.
4. Holding down the Control or Command key, select all species associated with this resource. (Some resources, like Tours, have no associated species.)
5. Leave the Text field blank to label this resource by its organization's name. To override this, enter a different name.
6. Enter the URL of the resource.
7. Optionally, enter a hint (more information about the resource).
(Hints are not currently displayed, but this may change.)
8. Finally, click SAVE.

### How do I add a Data Download or a Tour?
1. On the [Site Administration](http://legumefederation.lis.ncgr.org/admin/) page, scroll down to RESOURCE MANAGER and click on **Data downloads** or **Tours**.
2. Check that your resource does not already exist. Click the ADD DATA DOWNLOAD or ADD TOUR button.
3. From the list of existing organizations, select the one that provides this resource.
4. Leave the Text field blank to label this resource by its organization's name. To override this, enter a different name.
5. Enter the URL of the resource.
6. Optionally, enter a hint (more information about the resource). For Tours, the hint should describe where to find the Tour on the site (like 'Scroll halfway down and click the Tour button').
7. Finally, click SAVE.

### How do I register GWAS metadata?
1. Go to the [Register GWAS Data](https://www.legumefederation.org/en/resource_mgr/data/) form.
2. Select a genus and species, then one of its available genomes.
3. If necessary, edit the Origin text.
4. Enter the URL of your GWAS data file. This must be a valid URL ending with a file name like *&lt;your trait&gt;*.gwas
5. Enter your contact information (name and valid e-mail address).
6. Finally, click Register.

### How do I add a Tool?
1. On the [Site Administration](http://legumefederation.lis.ncgr.org/admin/) page, scroll down to RESOURCE MANAGER and click on **Tools**.
2. Check that your Tool does not already exist. Click the ADD TOOL button.
3. From the list of existing organizations, select the one that provides this Tool.
4. Leave the Text field blank to label this Tool by its URL (*not* organization name as the label implies - to be corrected later). To override this, enter a different name.
5. Enter the URL of the Tool.
6. Optionally, enter a hint. This is typically a description of what the Tool does.
7. Enter the input and output data types and the analysis type for this Tool. (Tool data types and analysis types live under the Resource Manager as well; both have only a Name field.)
8. Finally, click SAVE.

### How do I add an Announcement?
1. On the [Site Administration](http://legumefederation.lis.ncgr.org/admin/) page, scroll down to ANNOUNCEMENTS and click on **Announcements**.
2. Check that your announcement does not already exist. Click the ADD ANNOUNCEMENT button.
3. Enter the event's description (such as conference title), URL, and location.
4. Enter its start and end dates.
5. Finally, click SAVE.

### How do I add a Gene Linkout?
1. On the [Site Administration](http://legumefederation.lis.ncgr.org/admin/) page, scroll down to LINKOUT MANAGER and click on **Gene linkouts**.
2. Check that your gene linkout does not already exist. Click the ADD GENE LINKOUT button.
3. Enter the linkout's display name, the URL format (with field placeholders $1, $2, _etc_), and a regular expression (for the gene name) with enough captures to fill all the URL format's placeholders.
4. Specify whether this is a true linkout (which requests stored links from the URL) or a pseudo-linkout (which creates them on the fly).
5. Enter an example gene, to be used for automated testing.
6. Finally, click SAVE.

### How do I add a Genomic Region linkout?
1. On the [Site Administration](http://legumefederation.lis.ncgr.org/admin/) page, scroll down to LINKOUT MANAGER and click on **Genomic region linkouts**.
2. Check that your genomic region linkout does not already exist. Click the ADD GENOMIC REGION LINKOUT button.
3. Enter the linkout's display name, the URL format (with field placeholders $1, $2, _etc_), and a regular expression (for the sequence name) with enough captures to fill all the URL format's placeholders.
4. Specify whether this is a true linkout (which requests stored links from the URL) or a pseudo-linkout (which creates them on the fly).
5. Enter an example sequence and its start and end positions, to be used for automated testing.
6. Finally, click SAVE.

### How do I add an InterMine?
1. On the [Site Administration](http://legumefederation.lis.ncgr.org/admin/) page, scroll down to INTERMINE MANAGER and click on **InterMines**.
2. Check that your InterMine does not already exist. Click the ADD INTERMINE button.
3. Enter the mine name and URL.
4. Finally, click SAVE.
