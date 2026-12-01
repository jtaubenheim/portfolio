---
title: "Projects"
layout: archive
permalink: /projects/
author_profile: true
---

Links to various open-source projects I currently have in development. You will be directed to the main branch of the master repository here on GitHub. All projects are public and open-source, please feel free to reach out with thoughts/suggestions. I would love to hear your feedback. 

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