---
layout: page
title: News
eyebrow: Updates
lead: Announcements, talks, events and milestones from the MacLeOD project.
---

{% if site.posts and site.posts.size > 0 %}
<ul class="news-list">
{% for post in site.posts %}
  <li>
    <span class="muted small">{{ post.date | date: "%B %-d, %Y" }}{% if post.event %} · {{ post.event }}{% endif %}</span>
    <p><strong><a href="{{ post.url | relative_url }}">{{ post.title }}</a></strong></p>
    {% if post.summary %}<p class="muted">{{ post.summary }}</p>{% endif %}
    <p class="small"><a href="{{ post.url | relative_url }}">Read more →</a>{% if post.link %} · <a href="{{ post.link }}">Event page →</a>{% endif %}</p>
  </li>
{% endfor %}
</ul>
{% else %}
<p class="muted">No news yet.</p>
{% endif %}

