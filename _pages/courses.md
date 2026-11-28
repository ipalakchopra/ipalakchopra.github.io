---
layout: page
title: courses
permalink: /courses/
nav: true
nav_order: 4
---

<section class="courses-section">
  <h2>Courses Taken</h2>

  {% for course in site.data.courses %}
    <article class="course-entry">
      <div class="course-main">
        <h3 class="course-title">{{ course.name }}</h3>

        <div class="course-meta">
          <span class="course-code">{{ course.code }}</span>
          <span class="course-separator">·</span>
          <span>{{ course.semester }} {{ course.year }}</span>
        </div>
      </div>

      {% if course.url %}
        <a class="course-link"
           href="{{ course.url }}"
           target="_blank"
           rel="noopener noreferrer">
          {{ course.link_label | default: "Course Website" }}
          <i class="fa-solid fa-arrow-up-right-from-square"></i>
        </a>
      {% endif %}
    </article>
  {% endfor %}
</section>
