**Alco Prevention Canada has 2 website directories for French (/fr) and English (/en). There is also an index.html page for the homepage on the root of the server. Changes tot he homepage (alcoprevention.com) will have to be made on the index.html file to make it visible live.**

### **Change monthly special and webinar icon on homepage**

1. * Add special to both language directopries. See product-information file on how to add specials.
1. * APC should provide images for the new monthly special and webinar
1. * To edit the English and French homepage images, login to admin sections (i.e /fr/admin/ & /en/admin/) navigate to Catalog > Information
1. * Edit the homepage slide that corresponds to the special. See Homepage > Change banner in Git for instructions
1. * Login to the root of site using FTP
1. * Navigate to English language directory folder
1. * Go to /home/alconet/apc/en/catalog/view/theme/shop/template/common/home.tpl
1. * Edit Monthly Special iamge and Webinar Image & link to special
1. * Go to /home/alconet/apc/en/catalog/view/theme/shop/template/common/header.tpl
1. * Edit Monthly Special menu link to new Special
1. * Navigate to French language directory folder
1. * Go to /home/alconet/apc/fr/catalog/view/theme/shop/template/common/home.tpl
1. * Edit Monthly Special iamge and Webinar Image & link to special
1. * Go to /home/alconet/apc/fr/catalog/view/theme/shop/template/common/header.tpl
1. * Edit Monthly Special menu link to new Special
1. * Go to /home/alconet/apc/index.html
1. * Edit Monthly Special iamge and Webinar Image & link to special
1. * Edit Monthly Special menu link to new Special


### Add new information page

1. * Login to admin section
1. * Navigate using left hand menu to Catalog -> Information
1. * Click the blue "Add New" plus button on the top right
1. * Fill out fields, including alternate language tabs
1. * Click on the data tabe
1. * Enter an SEO keyword (no spaces, all lower case)
1. * Click the save icon on the top right
1. * Login to root using FTP
1. * Navigate to /home/alconet/apc/sitemap.xml
1. * Add new entries for information pages