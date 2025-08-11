---
layout: default
title: All Posts
---

<h1>All Posts</h1>

{% if site.posts.size == 0 %}
  <p>No posts found!</p>
{% else %}
  <ul>
    {% for post in site.posts %}
      <li>
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        - {{ post.date | date: "%-d/%-m/%Y" }}
      </li>
    {% endfor %}
  </ul>
{% endif %}