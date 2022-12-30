#### Jekyll - Static Site Generator <sup>[Docs](https://jekyllrb.com/docs/)</sup>

Jekyll is a static site generator. It takes text written in your favorite markup language and uses layouts to create a static website. You can tweak the site’s look and feel, URLs, the data displayed on the page, and more.

----

Jekyll Tutorial: [How to Create a Static Website](taniarascia.com/make-a-static-website-with-jekyll/) <sup>[alshedivat/al-folio](https://github.com/alshedivat/al-folio)</sup>

Configuration
In the main directory, there's a file called `_config.yml`. It looks like this:

```yml
# Site settings
title: Your awesome title
email: your-email@domain.com
description: > # this means to ignore newlines until "baseurl:"
  Write an awesome description for your new site here. You can edit this
  line in _config.yml. It will appear in your document head meta (for
  Google search results) and in your feed.xml site description.
baseurl: '' # the subpath of your site, e.g. /blog/
url: 'http://yourdomain.com' # the base hostname & protocol for your site
twitter_username: jekyllrb
github_username: jekyll

# Build settings
markdown: kramdown
```
Pretty obvious. There are two important things to know about the config file:

Changes made to _config.yml will not be watched by jekyll serve. You must restart and reserve Jekyll after any config changes.
All indentation is mandatory and must be made with two spaces, or else the file will not work.

-----

 * [youtube](https://www.youtube.com/watch?v=g6AJ9qPPoyc)
 * [youtube: Static Site Generator](https://www.youtube.com/watch?v=pxua_1vyFck&list=PLLAZ4kZ9dFpOPV5C5Ay0pHaa0RJFhcmcB&index=4&ab_channel=MikeDane)