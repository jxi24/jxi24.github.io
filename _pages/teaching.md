---
layout: page
permalink: /teaching/
title: Teaching
description: Courses taught at Michigan State University.
nav: true
nav_order: 4
---

<div class="courses">
  <h2 class="people-heading">Courses</h2>
  {% for course in site.data.teaching.courses %}
    <div class="course-card card mb-4">
      <div class="card-body">
        <div class="course-code">{{ course.code }}</div>
        <div class="course-info flex-grow-1">
          {% if course.title %}<h3 class="course-title">{{ course.title }}</h3>{% endif %}
          <div class="course-institution">{{ course.institution }}</div>
          <div class="course-terms">
            {% for term in course.terms %}<span class="course-term">{{ term }}</span>{% endfor %}
          </div>
          {% if course.description %}<p class="course-description">{{ course.description }}</p>{% endif %}
          {% if course.images %}
            <div class="course-gallery">
              {% for image in course.images %}
                <figure>
                  <img src="{{ image.file | prepend: 'assets/img/teaching/' | relative_url }}" alt="{{ image.caption | default: course.code }}" loading="lazy">
                  {% if image.caption %}<figcaption>{{ image.caption }}</figcaption>{% endif %}
                </figure>
              {% endfor %}
            </div>
          {% elsif site.data.teaching.show_placeholders %}
            <div class="course-gallery">
              {% for i in (1..site.data.teaching.placeholder_count) %}
                <div class="image-placeholder"><i class="fa-regular fa-image"></i><span>Course image</span></div>
              {% endfor %}
            </div>
          {% endif %}
          {% if course.url %}<a class="course-link" href="{{ course.url }}">Course page <i class="fa-solid fa-arrow-right"></i></a>{% endif %}
        </div>
      </div>
    </div>
  {% endfor %}
</div>

<!--
## Schools & lectures

Add invited lectures at summer schools, workshops, or short courses here.

## Mentoring

Add students and postdocs supervised here.
-->
