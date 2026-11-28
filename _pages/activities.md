---
layout: page
title: Activities
permalink: /activities/
nav: true
nav_order: 3
---

{% assign presentations = site.activity | where: "title", "Talks & Presentations" | first %}

{% assign volunteering = site.activity | where: "title", "Volunteering" | first %}

## Talks & Presentations

{% for item in presentations.list %}
  <h4>{{ item.title }}</h4>
  <p>
    {{ item.event }}
    {% if item.location %} · {{ item.location }}{% endif %}
    · {{ item.date | date: "%B %Y" }}
  </p>
  <p>{{ item.description }}</p>
  {% if item.link %}
    <a href="{{ item.link }}">Slides / Recording</a>
  {% endif %}
{% endfor %}

<hr>

## Volunteering

{% for item in volunteering.list %}
  <h4>{{ item.title }}</h4>
  <p>
    {{ item.organization }}
    · {{ item.date | date: "%B %Y" }}
  </p>
  <p>{{ item.description }}</p>
{% endfor %}
