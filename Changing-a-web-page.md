To get started, take a look at website/urls.py. Here you see what views will be loaded for a certain url. For example the main page has an empty pattern, it is the first url in the list. This line refers to an object MainView.

Next, take a look at website/views.py. Here you find the MainView class. It refers to a certain template name, which contains the page template that will be used. Also some context is defined here, that can be used dynamically in the page.

Now we can take a look at website/templates/website/index.html. Although this has the extension .html, you see that still some magic going on with curly brackets {% %} and {{ }}. Note how this page extends website/base.html, which contains some common parts of the html code.

You can now experiment by changing the html files to change the page.

It looks like bootstrap is used as a html and css framework. Probably themes can be downloaded as well.
