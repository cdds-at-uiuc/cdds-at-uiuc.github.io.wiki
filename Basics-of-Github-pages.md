# The basics

OK, so you want to edit the website. There are a few things you need to know. I'm going to say this now: some of this stuff is downright confusing, even once you've worked with it for a while. Certain keywords will apply to a billion different aspects of a given webpage, and how they propagate through the site isn't always clear. So hang in there and accept the weirdness for what it is.

So. Each page on the website is a Markdown file. That means that all the usual rules of Markdown apply. However, at the top of each Markdown file, there are some keywords and phrases, shown here for example on the teams page:

```
---
title: Group
layout: teams
description: Group
permalink: "/group/"
intro_image_absolute: true
intro_image_hide_on_mobile: false
---
```

I refer to this as the "frontmatter" or "preamble" of the page. It basically contains all the information that the under-the-hood components of the website need to know how to transfer what is in the page to an actual webpage. 

For example, in the above, `title: Group` refers to the title of the page that appears in the little tab on your web browser. `layout: teams` refers to which type of page we're talking about (see the `_layouts` folder for all of them). `permalink: "/group/"` gives the additional link for the webpage, i.e., this webpage will be located at `cdds-at-uiuc.github.io/group/`. `intro_image_absolute: true` says to display the main image (neglected on this page) regardless of web browser page size, and `intro_image_hide_on_mobile: false` says basically "no matter the size of someone's phone, display the main image". (If only we had one.)

Then the rest of the text that follows is what's on the page (not shown above). This is the general layout of every page on the website, and I imagine for most users, this is what's going to need to be futz'd with the most. 