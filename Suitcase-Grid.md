![Suitcase grid example](https://cloud.githubusercontent.com/assets/9325224/20020604/1b50dbe2-a2a0-11e6-9554-d9ab41cb4881.png)
## Overview
Do you have a view with content you would like to display in a responsive grid? This tutorial will show you how you can leverage suitcase's built-in functionality to create your own grid view.

## General Tutorial
First, set up your view. Be sure to use the fields view styling setting when setting everything up:
![Views settings](http://imgur.com/gUUJxrn.png)

After you have a view with all of your desired fields ready, it's time to add classes to our views fields. Click on the settings link under your view's format settings option set. In this dialog box, enter "luggage-gridrow" in the row class text box. Also, be sure to have the striping and views row classes boxes checked You should see something like this:
![luggage-gridrow settings](http://imgur.com/q1nQQX2.png)

Save your settings. Next, we want to add a class to the whole view. Under your view's advanced settings, click on the CSS class setting. Add "luggage-grid" as a class here, like this:

![luggage-grid class setting](http://imgur.com/5KbTbHP.png)

Save this setting, and then save your view. Go to your view page and double-check that your view is, in fact, styled like a grid now.

Next, we'll explore other styling options available for your suitcase grid.

## Additional Functionalities
### Green field text
If you'd like a field with some contrast to the rest of the theme, suitcase has styling for green text in views. To make your view field green, you need to add a class to the field.

In the views UI for your view, go to the settings for the field you'd like to color green. Click on the collapsed style settings option set. You should see a series of options about field styling. Check the box for customizing the field HTML. More options should appear. Within these options, check the box labeled with "Create a CSS Class." Here, enter "luggage-gridgreen" for the field class. You should see something like this:
![luggage-gridgreen settings](http://imgur.com/3yDfLj3.png)

You can see this in action on the luggage_people view's position field and the luggage_resources view's URLs.