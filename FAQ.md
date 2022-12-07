By: Adam Bauer 

Here are some FAQs, or "Frequently imaginable things that someone might want to do," which doesn't ring the same as FAQs, so I'm calling this FAQs.

# I wrote a paper. How do I add it to the site's publication list?
Easy as editing `pubs.md`. **Note the citation style that is currently implemented and copy it! Don't mix and match citation styles!**

Make sure you **bold** any CDDS@UIUC members on the paper! Also, consider adding the new publication to the _Featured work_ section of the appropriate research area! 

# Someone new joined the group. How do I add them to the group page?
Make a new Markdown file for them and put it in the `_team` folder. Once there, the easiest thing to do is just duplicate another team member's page and change out information until the individual's page looks right on the website. Also, you're going to have to change the `weight` parameter in the group member's page to maintain the current ordering:
- Cristi, with `weight: 1`
- Postdocs, in alphabetical order,
- Grad students, in alphabetical order,
- Undergrads, in alphabetical order,
- Alumni, in alphabetical order.

The new member's CV should go in the `cvs` folder, and their image can go in the `images` folder. Linking these files to their page should be straightforward if you consider other member's pages in the process.

## A note on analogous questions
The same approach as outlined above can be used for addressing a number of analogous questions, such as:
- "A new research field has been established, how do I make a page for it?"
- "I'm teaching a new class, how do I make a page for it?"
- "I have a new CDDS@UIUC event, how do I make a page for it?"

Simple: just make a new Markdown file or duplicate one of the files in the existing directory of interest, and change stuff until it looks good on the site.

# How do I change the announcements at the bottom of the home page? 
Navigate to `_data/features.json` and change the announcements there. Note there should be some template images for each type of announcement; a wad of money for a new grant, a paper for a new publication, a baby for new group members, a microphone for someone giving a talk, and so on, in the `images` directory. If you want to make a new icon, go for it, but **it needs to be a vector image (.svg file) for it to work!**

# How do I add a new page with a link in the top right navigation bar?
You'd do two things. First, you'd make the new Markdown file for your page, determine all its attributes for the frontmatter (probably by duplicating an existing page of the same type) and save it in the main directory. Then, you'd navigate to `/data/menus.yml` and add your menu name to the existing list, in whatever place you want it. Again, copying existing syntax and editing only what you need will be prudent.

# Someone new has been assigned to working on and curating the website. How do I credit them?
Edit the `woup-grebsite-team.md` file and add their name to the list. **Don't delete anyone else on the list!** The point is to have everyone who has ever worked on the website together on one page. ❤️ Make sure to give them their own emoji! 