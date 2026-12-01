---
title: "Notable Publications"
layout: archive
permalink: /publications/
author_profile: true
---

This archive consists of project deliverables and organizationally-impactful content that has been publicly distributed.

<div class="entries-list">
  {% for post in site.categories.publications %}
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