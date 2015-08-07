This page is a notice on how to edit Suiton wiki pages. Please read this before contributing to the Suiton wiki.

## General Syntax ##

We use Markdown in this wiki, [heres a reference](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet). Please learn your way around with this, as to avoid markup differences.

## Style ##

This section is for the markdown that is used, it will have no user facing changes, so does not particularly matter to the lay-reader.

Make sure to end each header with the appropriate amount of pound signs! `### test` is a valid `<h3>` tag in markdown, but it looks much cleaner to do `### test ###` instead. 

Also, after headers, leave a line of white space, please.

### Notable syntax ###

* Wiki links are made using `[ [` and `] ]` (without the spaces) with a `|` (pipe) to separate text from link. For example:

`[[link text to simple game | A simple game]]` renders this: [[link text to simple game | A simple game]]  

***Do NOT use conventional \[]() syntax for wiki-links.***

Don't use non-alphabetic characters in Wiki page names, because not all operating systems can handle
them when cloning Wiki as Git repository (for example, Windows doesn't support ":").

## The Main Table Of Contents ##

If you make a page, you will most likely want it to be displayed on the sidebar Table of Contents. When you create an article, please create a second edit of the sidebar ToC.

## Tables of Contents per page ##

When creating headers in markdown, we specify using a number of octothorpes (`#`) that define the header level. When we create a header `## Comments and Questions/Concerns ##` in an article entitled `Help Me` the corresponding link would be `help-me#comments-and-questionsconcerns` 

so when we go to make our table of contents, it would be in an unordered list, and using these qualified page fragment links.

## Adding Images ##

Images need to be added manually through a desktop interface (A.K.A. not through the github web interface). Images are stored in the `images/` of the Suiton wiki, which aren't accessed through the Suiton wiki's github interface. To add an image, you must clone the repo: `$ git clone https://github.com/suiton2d/suiton.wiki.git` add your images to the images folder using the appropriate naming scheme `my-page-name#` where # is the order of the picture displayed on the page (this can be omitted if only one image is used in the page, but recommended). Images are linked to with the following syntax (assuming the image is stored in the `images/` directory) `[ [images/my-page01.png] ]` (without the spaces in between brackets).


## Large Multi-Page Edits ##

Github's web interface is the only way that a non-contributor can easily edit a wiki. If a person is to make a large edit that spans multiple pages, it can be done via the web interface, but it is recommended to take the following steps:

* Fork the repo
* Clone your forked repo locally
* Make necessary changes
* Commit and push that to your forked repo
* Email a Suiton maintainer (who has commit rights) to clone your repo and push it themselves.

Github does NOT have a robust pull request system for wiki changes, so this is the way it is for non-trivial changes to the wiki. If you have any problems, **PLEASE** contact support@github.com with your wish list (hopefully something like "please make github wikis better! $IDEAS"). If you have a problem, it is necessary that you voice yourself to Github!

### Small Typo Fixes ###
Github wiki's diff system is not as robust as the diff system for code. If you make a tiny change, in the commit message please say "Fixed typo alpa -> alpha" or something of the sort.
