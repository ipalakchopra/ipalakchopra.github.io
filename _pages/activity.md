---
layout: page
title: activity
permalink: /activity/
nav: true
nav_order: 3
---

{% assign presentations = site.activity | where: "title", "Talks & Presentations" | first %}
{% assign volunteering = site.activity | where: "title", "Volunteering" | first %}

<section class="activities-section">
  <h2>Talks & Presentations</h2>

  {% for item in presentations.list %}
    <article class="activity-entry">
    <h3 class="activity-title">{{ item.title }}</h3>

      <div class="activity-event">
        {{ item.event }}
      </div>
        
      <div class="activity-date">
        {{ item.date }}
      </div>
      {% if item.description %}
        <p>{{ item.description }}</p>
      {% endif %}

      {% if item.url %}
        <a class="activity-link"
           href="{{ item.url }}"
           target="_blank"
           rel="noopener noreferrer">
          {{ item.link_label | default: "Slides / Recording" }}
          <i class="fa-solid fa-arrow-up-right-from-square"></i>
        </a>
      {% endif %}
    </article>
  {% endfor %}
</section>

<section class="activities-section">
  <h2>Volunteering</h2>

  {% for item in volunteering.list %}
    <article class="activity-entry">
    <h3 class="activity-title">{{ item.organization }}</h3>

      
      <div class="activity-date">
        {{ item.date }}
      </div>
      {% if item.description %}
        <p>{{ item.description }}</p>
      {% endif %}

      {% if item.url %}
        <a class="activity-link"
           href="{{ item.url }}"
           target="_blank"
           rel="noopener noreferrer">
          {{ item.link_label | default: "Slides / Recording" }}
          <i class="fa-solid fa-arrow-up-right-from-square"></i>
        </a>
      {% endif %}

    </article>
  {% endfor %}
</section>
