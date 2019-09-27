Welcome to the trdtnguyen.github.io wiki!

# Overall guide
* To install a new website: folk and follow the instruction from [academicpages/academicpages.github.io](https://github.com/academicpages/academicpages.github.io).
* How to write in Markdown format: [Writting on GitHub](https://help.github.com/en/categories/writing-on-github).
* When writing a block of codes in GitHub, you can specify the programming language for that block. Simply write the name of that language next by triple-quote mark (```). GitHub does that by using [Linguist](https://github.com/github/linguist) library. The list of supported prgramming languages could be found in [languages.yml](https://github.com/github/linguist/blob/master/lib/linguist/languages.yml)

# Customized 
* To change the overall information: change `_config.yml` file.
* To change the top navigation menu, change `_data/navigation.yml` file
* As a default, `_pages/about.md` is displayed when you enter the website. Change it as need.
* To change page font size, edit `.page__content` class in `_sass/_page.scss`.

# Adding new content
Suppose you want to add a new catagory named "resources" that consists of pages about useful resources such as websites, books, tips that you would like to share. Follow below steps to create the new catagory:
* Edit `_config.yml` file: There are two places you must add your new content: the `collections` key and the `defaults` key

```
...
collections:
  resources:
      output: true
      permalink: /:collection/:path/
...
```
```
...
defaults:
   # _resources
  - scope:
      path: ""
      type: resources
    values:
      layout: single
      author_profile: true
      share: true
      comment: false
...
```

* Edit `_data/navigation.yml`, add below code into the current file.
```
- title: "Resources"
    url: /resources/
```
* Create new directory named `_resources` and add a first page e.g., `phd_resource.md` into it.
```
---
title: "Useful resource for Ph.D students"
collection: resources
---

Useful website/book/info for Ph.D students.
```
Done. Refresh your server and see the result.

# Github + Jekyll eco-system
## Jekyll
[Jekyll](https://jekyllrb.com/) let you to program a set of .md/.html pages to generate static .html pages. It likes you use functions/modules to create a program. 
See [Step-by-step tutorial](https://jekyllrb.com/docs/step-by-step/01-setup/).
## Liquid
**Liquid** is a feature in Jekyll enables you to program a page using objects, tags, and filters.
## Front matter
**Front matter**: Tell Jekyll how to process liquid. Front matter's content begins and ends with the triple dash `---`. Think of front matter like the beginning part of your .c file where you declare header file and const.
## Layout
**Layout**: Is the abstract container that generate the common shared parts e.g., header, navigator, footer and dynamic generate the content using liquid. 
* To define a layout, creat a new .html file inside `_layouts` directory. Define the common shared parts of pages e.g., header, navigator, and footer. Make the content abstract using Liquid as you define the virtual method in C++.

**_layouts/default.html**
```html
<!doctype html>
<html>
  <head>
    <meta charset="utf-8">
    <title>{{ page.title }}</title>
  </head>
  <body>
    {{ content }}
  </body>
</html>
```

* To use a layout in a page, declare the name of layout int the front matter at the beginning of the page

**_pages/index.html**
```liquid
---
layout: default
title: Home
---
<h1>{{ "Hello World!" | downcase }}</h1>
```

## Include
What if a group a pages A shared a common html code C1 and group of pages B shared a common code C2? One solution is define different layouts for group A and group B. Another better solution is using include.

Include let you define a mall piece of code in html files located at ``_includes`` directory and use it dynamically inside the content of a page like a Macro in C++.

## Data
Separate data with code. Jekyll uses data as YAML files located in ```_data``` directory. A YAML file stores key: value pairs in JSON format. 

There are many usage for data files. One common usage is for navigator

**_data/navigation.html**
```yaml
- name: Home
  link: /
- name: About
  link: /about.html
```
**_includes/navigation.html**
```Liquid
<nav>
  {% for item in site.data.navigation %}
    <a href="{{ item.link }}" {% if page.url == item.link %}style="color: red;"{% endif %}>
      {{ item.name }}
    </a>
  {% endfor %}
</nav>
```

## Assets - CSS, js, image
Since Jekyll works with both .html and .md files, you could use javascript (js), CSS, and image similar to working alone with HTML. 

SASS is the extended version of CSS let you define formating code as module. Suppose you want to format the header and footer in different format, then it is a common pracise to have two .sass files for each part. Jekyll located .sass files in `_sass` directory.

Following is a common usage of CSS in Jekyll:
* Define a .sass file in `_sass`
* Define a .css file in `assets/css`, import the `.sass` file.
* Declare css file in the `<header>` of a layout