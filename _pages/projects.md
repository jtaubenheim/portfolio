---
title: "Projects"
layout: archive
permalink: /projects/
author_profile: true
---

Links to various open-source projects I currently have in development. All projects are public and open-source.

<div class="entries-list">
  {% for post in site.categories.projects %}
    <article class="entry">
      <h3 class="entry-title">
        <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      </h3>
      {% if post.date %}
        <p class="entry-meta">
          <small>{{ post.date | date: "%B %d, %Y" }}</small>
        </p>
      {% endif %}
      {% if post.excerpt %}
        <p class="entry-excerpt">
          {{ post.excerpt | strip_html | truncate: 200 }}
        </p>
      {% endif %}
    </article>
    <hr>
  {% else %}
    <p>No media entries found.</p>
  {% endfor %}
</div>