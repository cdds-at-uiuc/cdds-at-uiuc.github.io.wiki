By: Adam Bauer

# The basics

OK, so you want to edit the website. There are a few things you need to know. I'm going to say this now: some of this stuff is downright confusing, even once you've worked with it for a while. Certain keywords will apply to a billion different aspects of a given webpage, and how they propagate through the site isn't always clear. So hang in there and accept the weirdness for what it is.

So. Each page on the website is essentially just a Markdown file that gets processed by some `HTML` scripts. That means that all the usual rules of Markdown apply when you make a new page or edit an existing one. However, at the top of each Markdown file, there are some keywords and phrases, shown here for example on the teams.md page:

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

Then the rest of the text that follows is what's on the page (not shown in the above example). This is the general layout of every page on the website, and I imagine for most users, this is what's going to need to be futz'd with the most. 

# The not-so-basic

If you want to go under the hood, I'm afraid there isn't a whole lot of explaining I can do that is generally applicable. It's a lot of squinting at code, finding relevant modules and keywords, inferring from what is already built into the site, and incorporating all of these things in a way that makes sense. The way that I learned was primarily trail-by-oh-my-god-I-broke-the-site-again-god-damn-it.

But here are some (maybe) general tips to guide your intuition on where to look to solve your problem.

If you want to change the overall layout of a page (i.e., what gets displayed where, etc.) that generally can be found in one of the `.html` files in the `_layouts` folder. An example of a potential change here is making the `Group` page have two columns of post docs/grad students/undergrads/alumni instead of three. In this case, you'd edit the `teams.html` file. (Weirdly, you wouldn't edit `team.html`. Don't ask.)

If you just want to change the _content_ of a page and not how it looks, generally that's a matter of finding the right Markdown file and editing it.

Everything else will be a matter of poking and prodding around the repo and finding what you need. For example, after a bit of digging, Maile and I figured out how to change the default colors in the site by editing the `style.scss` file in the `assets` directory. I'm sorry it's not any simpler than that. I wish it was.

