---
layout: page
permalink: /group/
title: Group
description: Members of the research group at Michigan State University.
nav: true
nav_order: 5
---

<div class="people">
  {% if site.data.group.group_photo %}
    <figure class="group-photo">
      <img src="{{ site.data.group.group_photo | prepend: 'assets/img/group/' | relative_url }}" alt="Group photo">
      {% if site.data.group.group_photo_caption %}<figcaption>{{ site.data.group.group_photo_caption }}</figcaption>{% endif %}
    </figure>
  {% elsif site.data.group.show_placeholders %}
    <div class="image-placeholder group-photo-placeholder">
      <i class="fa-solid fa-people-group"></i>
      <span>Group photo coming soon</span>
    </div>
  {% endif %}
  {% for section in site.data.group.sections %}
    <h2 class="people-heading">{{ section.title }}</h2>
    <div class="row row-cols-1 row-cols-sm-2 row-cols-md-3">
      {% for person in section.members %}
        <div class="col mb-4">
          <div class="person-card card h-100">
            <div class="card-body">
              {% if person.photo %}
                <img class="person-avatar" src="{{ person.photo | prepend: 'assets/img/group/' | relative_url }}" alt="{{ person.name }}">
              {% else %}
                {% assign parts = person.name | split: ' ' %}
                <div class="person-avatar person-initials" aria-hidden="true">{{ parts.first | slice: 0 }}{{ parts.last | slice: 0 }}</div>
              {% endif %}
              <h3 class="person-name">{{ person.name }}</h3>
              <span class="person-role">{{ person.role }}</span>
              {% if person.topic %}<p class="person-topic">{{ person.topic }}</p>{% endif %}
              {% if person.website or person.github or person.email %}
                <div class="person-links">
                  {% if person.email %}<a href="mailto:{{ person.email }}" title="Email"><i class="fa-solid fa-envelope"></i></a>{% endif %}
                  {% if person.github %}<a href="https://github.com/{{ person.github }}" title="GitHub"><i class="fa-brands fa-github"></i></a>{% endif %}
                  {% if person.website %}<a href="{{ person.website }}" title="Website"><i class="fa-solid fa-globe"></i></a>{% endif %}
                </div>
              {% endif %}
            </div>
          </div>
        </div>
      {% endfor %}
    </div>
  {% endfor %}
</div>

<!--
## Collaborators

Add collaborators here.
-->
