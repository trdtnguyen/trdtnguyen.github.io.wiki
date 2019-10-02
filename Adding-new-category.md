
Suppose you want to add a new category named "resources" that consists of pages about useful resources such as websites, books, tips that you would like to share. Follow the below steps to create the new category:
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

* Create `_pages\resources.html` page that the url in `_data/navigation.yml` will link to. This page list out all pages in the "resources" directory.

```
---
layout: archive
title: "Resources"
permalink: /resources/
author_profile: true
---

{% include base_path %}


{% for post in site.resources %}
  {% include archive-single.html %}
{% endfor %}
```
* Create new directory named `_resources` and add a first page e.g., `phd_resource.md` into it.
```
---
title: "Useful resource for Ph.D students"
collection: resources
---

Useful website/book/info for Ph.D students.
```
Note that the header is necessary. The system uses the value assigned for the `collection` key to group a page to a collection.
Done. Refresh your server and see the result.