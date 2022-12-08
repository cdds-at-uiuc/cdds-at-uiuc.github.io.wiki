By: Adam Bauer

In this page I'm going to give a general rundown of each directory/folder and what it contains. If you're looking for something specific, I'd recommend using the sidebar for navigation, as the list of files shown here is quite long.

# `_classes`
Contains the Markdown files fore each class on the `Classes` page.

# `_data`
Contains files that hold information that propagate throughout the site. 

## `contact.yml`
Basically contains the information shown in the Contact button.

## `features.json`
Contains the three announcements at the bottom of the home page.

## `menus.yml`
Organizes the top navigation bar (links to different pages) as well as the footer with links to the `Home` and `Contact` page (and you could add more if you want here).

## `seo.yml`
Contains social information for site developer and little blurb about who developed the site, as well as who in CDDS edited and curated the site.

## `social.json`
Info about group social media.

# `_events`
Contains all the Markdown files for the `Events` page.

# `_includes`
Contains a bunch of `html` code for different modules in the site. Not going to try and describe all of them in detail, but I can't imagine a lot of reasons why these would have to be edited in the future, other than...

## `header.html`
Contains header information, as well as the link that clicking on the group logo (i.e., the stylized CDDS@UIUC logo on the top left) sends you to. If we ever switch to a custom domain name, this will need to be changed to the site home page name, because something broke when we ported the site and now the link is hard coded. Sorry! 

# `_layouts` 
Contains all the page layouts. Generally, if you want to edit a page, edit the _plural_ version, such as `classes.html`, **not** `class.html`.

# `_sass`
Any graphical changes can be made here, from changing image sizes to colors. If something you added looks strange, try looking up the variable name for what you edited in the _sass files and you may be able to make any changes there.

_pages has page specific things (especially important for the group page and editing how everyone's profiles look there).

components has general code for components that are all over the website, like buttons, headers, and titles.

For example, if you wanted to edit the font size in one of the buttons on the homepage you'd go to `/_sass/components/_buttons.scss` and change the font size directly there.

# `_services`
This is where the research area Markdown files are stored because I never figured out how to change the name of the folder and have the research webpage recognize the change! 

# `_team`
Contains all the Markdown files of team members. 

## A note on team pages
The way the team members are ordered is based on the `weight` keyword in the frontmatter of the Markdown file. So if someone comes into the group with a last name that starts with A as a grad student, _everyone's_ Markdown file needs to be edited. It's a pain but I've got no better way of doing it. The list is currently structured as
- Cristi, with `weight: 1`
- Postdocs, in alphabetical order,
- Grad students, in alphabetical order,
- Undergrads, in alphabetical order,
- Alumni, in alphabetical order.

# `.vscode`
Contains presets that I guess my Visual Studio Code made without my permission. Oh well!

# `assets`
Contains external files that are important for the site to render.

## `css`
In this folder resides `style.scss`. Edit with care. This file contains all the information about colors, links, fonts, and so on in the site. (If you have questions about how to change this, I'd recommend asking Maile.)

## `fonts`
Contains font files, which are apparently `.woff2` files.

## `js`
Contains one single Java file. I haven't the foggiest what it does.

# `cvs`
Contains everyone's CV.

# `images`
Contains a variety of images.

team has everyone's profile picture, standardized to be 500 x 500 pixels and saved as pngs. They are mostly transparent, although yours doesn't have to be! 

# `posters`
Contains group member posters.

# `syllabi`
Contains syllabi for classes pages. (Noticing a trend?)


