## Initial Setup
* Create a GitHub account/login to GitHub
* Download [GitHub Desktop](https://desktop.github.com/)

## Creating your fork
* fork the master branch at [Adscititious master](https://github.com/jackbuehner/Adscititious)
* clone your fork to your computer using GitHub Desktop

## Adding app
### App page
* duplicate the page `APP_onenote.html` and name it `APP_(name-of-app).html`
* change the app image
    * locate the image file by opening the app's page on the [Online Microsoft Store](https://www.microsoft.com/en-us/store/b/home)
    * determine the color of the app tile using your browser's eyedropper tool (usually located in developer tools F12)
    * replace the image url and color
    * _image for replacing_
* change the app name and developer
* add the app description
* add the app features list
* add the what's new section

![](https://i.imgur.com/Rk8xyEs.png)\
Pink: image link\
Purple: image background color\
Blue: app name\
Light blue: publisher\
Orange: description\
Yellow: what's new\
Brown: features

NOTE: each `p` creates a new line

### App card/tile
* add a new app card
    * copy an existing app card
    * change the image url and color
    * change the app name
    * change the app rating
* change app card link to app page created in the previous section

![](https://i.imgur.com/1BlFMxX.png)\
Orange: app section html element\
White: section name\
Red: name of app page\
Pink: image link\
Purple: image background color\
Yellow: app rating

Note: If the app does not fit in an existing category, please create a new category - copy the structure from other categories

## Merging changes with jackbuehner/Adscititious
* on the home page for your fork, click **New pull request**
* select `jackbuehner/Adscititious` as `base fork` and set `base` to `master`
* review your changes, and when ready, click **Create pull request**
* use this title format for the title: _Add app (app-name)_
    * example: _Add app OneNote, Word Mobile, PowerPoint Mobile_
* in the comment box, include a short description (1 sentence) for each app
* upload each .APPX or .APPXBUNDLE
    * DO NOT RENAME THE FILES