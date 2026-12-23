---
layout: minimal
title: Blog
description: Amit Te'eni's blog, where he shares his thoughts on physics, math, and everyday life.
---
[← Back to Main Page](/)

---

# My Blog

Welcome to my thoughts on physics, math, and everyday life.

### All Posts
<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url }}">{{ post.title }}</a> - {{ post.date | date: "%B %d, %Y" }}
    </li>
  {% endfor %}
</ul>
