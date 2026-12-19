---
layout: page
title: Projects
permalink: /projects/
description: Event generators and software tools for collider and neutrino physics.
nav: true
nav_order: 3
display_categories: [Collider, Neutrino]
horizontal: false
---

<!-- pages/projects.md -->
<div class="projects">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  {% assign categorized_projects = site.projects | where: "category", category %}
  {% assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_projects = site.projects | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_projects %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_projects %}
      {% include projects.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>

{% if site.data.repositories.other_code %}

<div class="other-code-section">
  <a id="other-code" href=".#other-code">
    <h2 class="category">Other code</h2>
  </a>
  <div class="other-code row row-cols-1 row-cols-md-2">
    {% for repo in site.data.repositories.other_code %}
      <div class="col mb-3">
        <a class="other-code-card card h-100" href="{{ repo.url }}">
          <div class="card-body">
            <h3 class="card-title"><i class="fa-brands fa-{{ repo.host }}"></i> {{ repo.name }}</h3>
            <p class="card-text">{{ repo.description }}</p>
          </div>
        </a>
      </div>
    {% endfor %}
  </div>
</div>
{% endif %}
